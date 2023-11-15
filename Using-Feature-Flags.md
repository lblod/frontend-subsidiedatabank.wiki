## General
This repository uses Feature Flags to toggle certain features during development/production. So we don't end up with long-lived feature branches. The ember addon for this is [https://github.com/kategengler/ember-feature-flags](https://github.com/kategengler/ember-feature-flags).

Feature Flags are intended to be short-lived. Once the feature is ready for production, make sure to remove the Feature Flag and their checks. We default the feature flags to false, and explicitly set them to true during development. This way they don't end up accidentally in production or other environments.

## How to add a new Feature Flag
Simply visit the `config/environment.js` and add your new flag to the `featureFlags`. Make sure to set it to false by default.
```
    featureFlags: {
      yourNewFeatureFlag: false
    },
```

Below that you can set the Feature Flag to true during development:
```
  if (environment === 'development') {
    ENV.featureFlags['yourNewFeatureFlag'] = true;

  }
```

## How to toggle a Feature Flag
Change the value of the Feature Flag in `config/environment.js`. 

> [!NOTE]
> During development toggling the feature flags can appear to be not changing with the live-reload. So make sure to save the file to trigger a reload more than once. Or simply do a full reload manually.

## How to add Feature Flags checks in your code
In `.js` files you can access the Feature Flag with: `this.features.get('yourNewFeatureFlag')` or `this.features.isEnabled('yourNewFeatureFlag`)`

In `.hbs` files you can add an if check and access the Feature Flag with:
`{{#if this.features.yourNewFeatureFlag}}`

> [!IMPORTANT]
> In order to access the Feature Flags, you need to inject the `features` service in the corresponding `.js` file. If there isn't yet a backing `.js` file, simply create one.

Example of the service injection:
```
import { inject as service } from '@ember/service';

export default class MyComponent extends Component {
  @service features;
}
```
For more information check out the ember-feature-flags readme: [https://github.com/kategengler/ember-feature-flags](https://github.com/kategengler/ember-feature-flags).
