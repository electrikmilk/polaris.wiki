## Canvas Input

A `CanvasInput` is a `CanvasRoundedBox` with subobjects for the cursor, placeholder, and text.

By default, it renders a white rounded box with a light border and a shadow to the screen at the `x` and `y` position provided. If given, it renders a gray placeholder on top which only appears if there is no value. It renders a blinking cursor when clicked on that hides when clicked outside.

<img width="202" alt="Screenshot 2025-03-01 at 15 51 12 copy" src="https://github.com/user-attachments/assets/e2f88852-0b3d-4253-9205-82b3e77d854b" />

It has a `focused` property that is set to `true` when it is clicked on and `false` when it is clicked outside.

It fits its width to the placeholder text if not given an explicit width. 

```javascript
import {CanvasInput} from 'polaris';

const input = new CanvasInput(placeholder: String, x: Number = 0, y: Number = 0);
```

It collects text input from the user and stores it in the `value` property on the object.

## Canvas Button

A `CanvasButton` is a `CanvasRoundedBox` with a subobject for the text.

By default, it renders an orange rounded box with the label text given inside of it with a shadow.

<img width="101" alt="Screenshot 2025-03-01 at 15 51 12 copy 2" src="https://github.com/user-attachments/assets/5849e19e-e149-4d27-9fe6-0345e2d4ff27" />

```javascript
import {CanvasButton} from 'polaris';

const button = new CanvasButton(label: string, x: Number = 0, y: Number = 0);
```

To add a function call when the button is clicked extend the `CanvasButton` class and override the `onClick(ctx, canvas)` method.

```javascript
class SubmitButton {
    constructor() {
        super("Submit", 20, 20);
    }

    onClick(ctx,canvas) {
        //
    }
}
```

You can update the text label of the button using the `setLabel(newLabel: String)`.