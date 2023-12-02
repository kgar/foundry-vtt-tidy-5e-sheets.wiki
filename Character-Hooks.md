## `tidy5e-sheet.prepareResources`

A hook event that fires after resources have been prepared for rendering. The array of resources can be altered in order to see changes on the sheet.

### Example: Adding a Custom Resource

Here is an example of adding a single custom resource with flag-based data to the resources array

```js
Hooks.on("tidy5e-sheet.prepareResources", (tidyResources, actor) => {
  // If the custom resource entry is already on the actor, get it; else, create a new one
  const myCustomResource = getProperty(
    actor,
    "my-module-id.my-custom-resource"
  ) ?? {
    name: "my-custom-resource",
    label: "",
    labelName: "flags.my-module-id.my-custom-resource.label",
    placeholder: "My Custom Resource",
    value: null,
    valueName: "flags.my-module-id.my-custom-resource.value",
    max: null,
    maxName: "flags.my-module-id.my-custom-resource.max",
    sr: false,
    srName: "flags.my-module-id.my-custom-resource.sr",
    lr: false,
    lrName: "flags.my-module-id.my-custom-resource.lr",
  };

  // Put the custom resource into the resources array.
  tidyResources.push(myCustomResource);
});
```

![image](https://github.com/kgar/foundry-vtt-tidy-5e-sheets/assets/4632129/93534e69-edd7-417a-91d3-6b34544ab85e)

### `TidyResource` type

```ts
/**
 * The data needed to render a resource to the sheets.
 */
export type TidyResource = {
  /**
   * The name of the resource (e.g., "my-custom-resource", "fourth", "fifth", etc.)
   */
  name: string;
  /**
   * The label which will appear in the text input of the resource (e.g., "Lay on Hands Pool")
   */
  label: string;
  /**
   * The HTML form input-friendly name which will be used to save the label.
   */
  labelName: string;
  /**
   * The text to show when no label is present. Localization keys are also valid.
   */
  placeholder: string;
  /**
   * The value of the left number, or the remaining number of the resource.
   */
  value: number | null;
  /**
   * The HTML form input-friendly name which will be used to save the value.
   */
  valueName: string;
  /**
   * The value of the right number, or the max number of the resource.
   */
  max: number | null;
  /**
   * The HTML form input-friendly name which will be used to save the max.
   */
  maxName: string;
  /**
   * Represents whether this field replenishes on a short rest.
   */
  sr: boolean;
  /**
   * The HTML form input-friendly name which will be used to save sr.
   */
  srName: string;
  /**
   * Represents whether this field replenishes on a long rest.
   */
  lr: boolean;
  /**
   * The HTML form input-friendly name which will be used to save lr.
   */
  lrName: string;
} & ExtensibleComponent;

export type ExtensibleComponent = {
  /**
   * An array of strings to apply as classes to the containing element of the resource.
   */
  cssClasses: string[];
  /**
   * An object of data that will be applied to the containing element as "data-" attributes.
   * For example, { "hello": "world", "letUsCode": true} becomes `data-hello="world" data-letUsCode="true"` on the resource.
   * This is useful for embedded extra information if needed.
   */
  dataset: Record<string, string>;
};
```

