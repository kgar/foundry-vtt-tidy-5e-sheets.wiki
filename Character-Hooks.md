## `tidy5e-sheet.prepareResources`

A hook event that fires after resources have been prepared for rendering. The array of resources can be altered in order to see changes on the sheet.

### Example: Adding a Custom Resource

Here is an example of adding a single custom resource with flag-based data to the resources array

```js
Hooks.on("tidy5e-sheet.prepareResources", (tidyResources, actor) => {
  // If the custom resource entry is already on the actor, get it; else, create a new one
  const myCustomResource = getProperty(
    actor,
    "flags.my-module-id.my-custom-resource"
  ) ?? {
    label: 'My Default Label',
    value: null,
    max: null,
    sr: false,
    lr: false
  };

 const resourceModel = {
    name: "my-custom-resource",
    label: myCustomResource.label,
    labelName: "flags.my-module-id.my-custom-resource.label",
    placeholder: "My Custom Resource",
    value: myCustomResource.value,
    valueName: "flags.my-module-id.my-custom-resource.value",
    max: myCustomResource.max,
    maxName: "flags.my-module-id.my-custom-resource.max",
    sr: myCustomResource.sr,
    srName: "flags.my-module-id.my-custom-resource.sr",
    lr: myCustomResource.lr,
    lrName: "flags.my-module-id.my-custom-resource.lr",
  };

  // Put the custom resource into the resources array.
  tidyResources.push(myCustomResource);
});
```

![image](https://github.com/kgar/foundry-vtt-tidy-5e-sheets/assets/4632129/93534e69-edd7-417a-91d3-6b34544ab85e)

API / Hooks documentation is coming soon.
