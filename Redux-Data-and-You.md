# "The Great Reducer Reduction"

## The Old
Previously, with our redux request helpers we had to create a new reducer-epic combo _per request type_. This meant that requesting a search of packages, requesting a list of packages relating to a vendor, requesting a single package, and selecting a package all had their own reducer-epic combo even though they are all requesting the same type of resource: packages.

To drive home how not-ideal this was, here's a list of the reducer-epic combos we created:

- Status
- Configuration
- Configuration update
- Vendor
- Vendor search
- Vendor packages
- Package
- Package selection
- Package search
- Package titles (customer resources)
- Title
- Title search
- Title packages (customer resources)
- Customer resource
- Customer resource selection

Yea... that's 15 reducers and 15 epics for 6 resources!

## The New
Introducing our streamlined data layer! Now there is a single reducer-epic combo for all of our requests made to **JSON API resources**. 

_(Important note: the new data layer only works with JSON API resources as of now)_

The single request epic is responsible for sending all requests from our app. Any resource specific data needed to make the request lives in the action created to trigger it. This allows us to really customize where our request is going, and what data it will send, simply by utilizing action creators.

The single data reducer is where all of the state for our requested records live; along with the state for the requests themselves. This opens up side-loading records into other resource-types, and allows us to separate the state for requests and records (since there can be multiple different types of requests for a single record).

## The Redux
So, how do we make requests and retrieve records from the store? Before, along with the reducer-epic combo, we needed to define action creators to trigger these requests. Then we simply just pick off the relevant piece of the state in our route. 

Now, that isn't the case anymore. Making the requests still happens in action creators, but now those action creators are specific to a resource type and defined by extending a `Model` class. To retrieve these requested records from the data store, you could just reach into the resource type hash and pluck out your record(s), but then you'll have to find the request that goes with it, along with any relationship data as well. Instead, the `Resolver` can look up records based on the resource type and request parameters used to fetch said record, _and_ it can look up any related resources as well (provided you defined and registered your `Model` properly).

## The Resolver
The Resolver is responsible for looking up data from the _current state_. In order for the resolver to stay up-to-date with the latest changes, you should create a new resolver _any time the data state changes_. The `createResolver` function will provide the resolver with the model classes it needs. You should never use `new Resolver(state, models)` directly. All of this means doing the following when you map state to props in your connected components:

```javascript
const mapStateToProps = (state) => ({
  resolver: createResolver(state.eholdings.data)
});
```

To **find** a single record which you may or may not have triggered a request for, simply call the `find()` method with the type of resource you're looking for, and the `id` of the record.

```javascript
let vendor = resolver.find('vendors', 19);
```

This will return an instance of `Model` for the specific resource type's model (more on models below). The record's data will be available as properties provided you defined them in your resource's model.

---

To **query** for a set of records, call the `query()` method with the type of resource _and the parameters used to make the query request_. The `query()` method works by first looking up the request you made, and once it is resolved with records it will map those records to a `Collection` of `Models` for the resource type.

```javascript
let vendors = resolver.query('vendors', { q: 'ebsco' }); 
```

`Collection` objects define a `map()` method that works just like a typical `map()` function in which you can map over the record models. `Collection` objects also provide some useful request information similarly to models (more below).

### Models
To request resources and look up records using the resolver, you must define a `Model` for the type of resource you are requesting. A model is responsible for providing the data from the record along with data related to the state of the record (`isLoading`, `isLoaded`, `isSaving`, etc). A model also provides the last request made for the record via the `request` property; of which defines `isPending`, `isResolved`, `isRejected`, and `errors`. When a record is saved (updated), you may also access the `update` property. Which is the request object created specifically for sending the PUT request made during the update.

Models are created via a `model` decorator. The class you decorate will provide the default attributes and relationship definitions. The decorator also takes an optional configuration allowing you to customize the default type and path inferred during the model class creation.

```javascript
import { model, hasMany, belongsTo } from './model';

@model({
  // This is the model's resource type. It is used to look up this model 
  // when retrieving records and it should match the `type` returned from 
  // the JSON API resource. By default, this becomes the lowercase, 
  // pluralized form of the decorated class name.
  type: 'vendors',

  // This is the path used when requesting records of this type. When 
  // requesting multiple records, query params are added. When requesting 
  // a single record, the ID is appended. When requesting related resources 
  // for a record, the ID is appended along with the related resource's 
  // relationship key. By default this is simply `/${this.type}`.
  path: '/eholdings/jsonapi/vendors'
})
class Vendor {
  // Attributes that will be mapped to properties of the model instance. 
  // If an attribute is not specified here it will not be present on the model 
  // returned by the resolver. The values of these attributes become the 
  // default values when the record has not been loaded, or the loaded record 
  // does not include the attribute itself.
  name: '',
  packagesSelected: 0,
  packagesTotal: 0,

  // Relationships defined in the `relationships` key of the returned JSON API 
  // resource. The only argument to these relationship helpers determine the type
  // of relationship this resource has with another. If the resource type differs
  // from the relationship key, a string may be given to the helper functions
  // for `hasMany` and `belongsTo` to indicate the actual resource type.
  packages: hasMany(),

  // for a package that specifies a vendor relationship you might do:
  // vendor: belongsTo('vendors')
  };
}
```

Models provide static methods for creating request actions to dispatch to the redux store (which is later handled by our request epic).

```javascript
dispatch(Vendor.find(id));
// => dispatches an action to request a `vendors` resource with the specified ID

dispatch(Vendor.query({ q: 'ebsco' }));
// => dispatches an action to request a search of `vendors` with provided query params

dispatch(Vendor.queryRelated(id, 'packages'));
// => dispatches an action to request `packages` which are related to the specific 
// `vendors` resource via the vendor id and the relationship key

dispatch(Vendor.save(vendor));
// => dispatches an action to send an update request to the server; the payload must be
// a model of the same type
```

To retrieve the proper records from the store when making a `query` request, you must tell the resolver about the query params used to make the request. This is so the resolver can return the right records from the store that the request responded with.

You can update a record by directly setting its model attributes and using it as the argument to the `save` action. This action simply transforms the model back into a JSON API payload with the new attributes via the model's `serialize` method.

### Collections
Collections are just collections of models. A `Collection` object has some handy properties to determine the status of it's models: `isLoaded`, `isLoading`, `length`, and `request` (the last request made for this collection).

Collections also define a `map()` method to map over it's models. When a resource defines a `hasMany` relationship, the property of that model will return a Collection of related resources (see the example below for `vendor.packages`).

## Hooking it all up
Once you define the model for a resource type, you must pass that model to the resolver constructor so it can reliably look up the models for specific resource types later. There is a helper function found in `redux/index.js` called `createResolver` that automatically supplies the current app models. If you add a new model, you must pass it in here along with the other models.

Once you have defined some models, you simply need to connect the right pieces in your connected components:

```javascript
export default connect(
  ({ eholdings: { data } }, { match }) => ({
    vendor: createResolver(data).find('vendors', match.params.vendorId)
  }), {
    getVendor: (id) => Vendor.find(id, { include: 'packages' })
  }
)(VendorShowRoute);
```

Then in your component, call `getVendor` to make the request for a vendor. The `vendor` prop will have access to the request state and eventually the record for a matching vendor.

```javascript
componentWillMount() {
  let { getVendor, match } = this.props;
  getVendor(match.params.vendorId);
}

render() {
  let { vendor } = this.props;

  return vendor.isLoading ? (
    <Icon name="spinner" />
  ) : (
    <div>
      <h1>{vendor.name}</h1>
      <p>{vendor.packagesSelected}/{vendor.packagesTotal} packages selected</p>
      <ul>
        {vendor.packages.isLoading ? (
          <Icon name="spinner" />
        ) : vendor.packages.map((pkg) => (
          <li key={pkg.id}>
            <span>{pkg.name}</span>
            <span>{pkg.isSelected ? 'Selected' : 'Not Selected'}</span>
          </li>
        ))}
      </ul>
    </div>
  );
}
```