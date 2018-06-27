A button is going to trigger an action.

* **Prefix:** `btn`
* **Default**

    | Default | Name | Description |
    |---|---|---|
    | Button | `btn` | A standard button, as default |

* **Attributes**

    | Attributes | Name | Description |
    |---|---|---|
    | Primary | `primary` | Primary button |
    | Secondary | `secondary` | Secondary button |
    | Basic | `basic` | Basic design of a button |
    | Labeled | `labeled` | A Button that have a label |
    | Group | `buttons` | Buttons can exist together as a group |
    | Horizontal | `horizontal` | Horizontally grouped buttons |
    | Vertical | `vertical` | Vertically grouped buttons |
    | Fill | `fill` | Set button's text color to white, background color = border color |
    | Line | `line` | Set button's background color to white, border color = text color |
    | Up | `up` | A button with no bottom border radius |
    | Down | `down` | A button with no top border radius |
    | Center | `center` | A button with no border radius |
    | Left | `left` | A button with no right border radius |
    | Right | `right` | A button with no left border radius |
    | Small | `small` | Small button |
    | Medium | `medium` | Medium button, default size |
    | Large | `large` | Larger button |
    | Colors | `yellow` | set button's color |



---
## 1. Types

### 1.1 Default

* Default Button
* **Example**
    ```html
    <div class = "btn"></div>
    ```
* Primary Button
* **Example**
    ```html
    <div class = "primary btn"></div>
    ```
* Secondary Button
* **Example**
    ```html
    <div class = "secondary btn"></div>
    ```

### 1.2 Basic

* Basic, simple design of a button
* **Example**
    ```html
    <div class = "basic btn"></div>
    ```

### 1.3 Inverted

* 
* **Example**
    ```html
    ```

### 1.4 Icon

* button with only icon
* **Example**
    ```html
    <div class = "basic btn">
        <i class = "icon cloud"></i>
    </div>
    ```
* button with text and icon
* **Example**
    ```html
    <div class = "basic btn">
        <i class = "left icon cloud"></i> cloud
    </div>
    <div class = "basic btn">
        cloud <i class = "right icon cloud"></i>
    </div>
    ```

### 1.5 Label

* A button with label on its left
* **Example**
    ```html
    <div class = "labeled btn"> 
        <div class = "basic button">
            <i class = "left icon mail"></i> mail
        </div>
        <div class = "label">receive</div>
    </div>
    ```

### 1.6 Labeled Icon

* 
* **Example**
    ```html
    ```

### 1.7 Animated

* 
* **Example**
    ```html
    ```

---
## 2. Groups

### 2.1 Buttons

* Buttons can exist together as a group
* **Example**
    + horizontal grouped buttons
    ```html
    <div class = "horizontal buttons">
        <div class = "basic left btn">Left</div>
        <div class = "basic center btn">Center</div>
        <div class = "basic right btn">Right</div>
    </div>
    ```
    + vertical grouped buttons
    ```html
    <div class = "horizontal buttons">
        <div class = "basic left btn">Left</div>
        <div class = "basic center btn">Center</div>
        <div class = "basic right btn">Right</div>
    </div>
    ```
    + Set grouped variations 
    ```html
    <div class = "horizontal buttons">
        <div class = "basic left btn">Left</div>
        <div class = "basic center btn">Center</div>
        <div class = "basic right btn">Right</div>
    </div>
    ```

### 2.2 Icon Buttons

* 
* **Example**
    ```html
    ```

---
## 3. States

### 3.1 Active

* 
* **Example**
    ```html
    ```

### 3.2 Disabled

* 
* **Example**
    ```html
    ```

### 3.3 Loading

* 
* **Example**
    ```html
    ```

---
## 4. Variations

### 4.1 Colored

* 
* **Example**
    ```html
    ```

### 4.2 Size

* 
* **Example**
    ```html
    ```

### 4.3 Toggle

* 
* **Example**
    ```html
    ```

### 4.4 Positive

* 
* **Example**
    ```html
    ```

### 4.5 Negative

* 
* **Example**
    ```html
    ```

### 4.6 Fluid

* 
* **Example**
    ```html
    ```

### 4.7 Circular

* 
* **Example**
    ```html
    ```

### 4.8 Horizontal Attached

* 
* **Example**
    ```html
    ```

### 4.9 Vertical Attached

* 
* **Example**
    ```html
    ```