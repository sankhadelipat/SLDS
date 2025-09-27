# Salesforce Lightning Design System (SLDS) - Comprehensive Class Reference

A complete, organized documentation of all SLDS classes for Lightning Web Components (LWC) development, structured similar to Tailwind CSS documentation for better developer experience.

## Table of Contents

1. [General Utility Classes](#general-utility-classes)
2. [Layout Classes](#layout-classes)
3. [List Classes](#list-classes)
4. [Styling Classes](#styling-classes)
5. [Component Classes](#component-classes)

---

## General Utility Classes

General-purpose utility classes for common UI behaviors.

### Print
Control the visibility of specific elements when you print a page.

| Class | Description |
|-------|-------------|
| `slds-print-only` | Show only when printing |
| `slds-no-print` | Hide when printing |

### Scrollable
Manage scrolling behavior for specific content containers.

| Class | Description |
|-------|-------------|
| `slds-scrollable` | Make container scrollable |
| `slds-scrollable_x` | Enable horizontal scrolling |
| `slds-scrollable_y` | Enable vertical scrolling |

### Visibility
Specify the visibility of elements by showing and hiding.

| Class | Description |
|-------|-------------|
| `slds-hide` | Hide element |
| `slds-show` | Show element |
| `slds-hidden` | Make element invisible but keep in layout |
| `slds-visible` | Make element visible |
| `slds-show_small` | Show on small screens and larger |
| `slds-show_medium` | Show on medium screens and larger |
| `slds-show_large` | Show on large screens and larger |
| `slds-hide_small` | Hide on small screens |
| `slds-hide_medium` | Hide on medium screens |
| `slds-hide_large` | Hide on large screens |

### Interactions
Set of utilities that provide interaction.

| Class | Description |
|-------|-------------|
| `slds-is-interactive` | Make element interactive |
| `slds-no-pointer-events` | Disable pointer events |
| `slds-has-focus` | Apply focus styles |

---

## Layout Classes

Layout classes keep product layouts consistent and predictable with various screen sizes.

### Alignment
Control how elements are positioned and arranged within their containers.

| Class | Description |
|-------|-------------|
| `slds-align_absolute-center` | Absolutely center children content |
| `slds-text-align_left` | Align text to the left |
| `slds-text-align_center` | Align text to the center |
| `slds-text-align_right` | Align text to the right |
| `slds-grid_align-center` | Center grid items horizontally |
| `slds-grid_align-spread` | Distribute grid items evenly |
| `slds-grid_align-end` | Align grid items to the end |
| `slds-grid_vertical-align-start` | Align grid items to the top |
| `slds-grid_vertical-align-center` | Center grid items vertically |
| `slds-grid_vertical-align-end` | Align grid items to the bottom |

### Float
Control how elements wrap around each other in a layout.

| Class | Description |
|-------|-------------|
| `slds-float_left` | Float element to the left |
| `slds-float_right` | Float element to the right |
| `slds-clearfix` | Clear floated elements |

### Grid System
Create responsive layouts using flexbox-based grid system.

#### Basic Grid Classes

| Class | Description |
|-------|-------------|
| `slds-grid` | Initialize a grid container |
| `slds-col` | Create a flexible grid column |
| `slds-wrap` | Allow grid items to wrap |
| `slds-nowrap` | Prevent grid items from wrapping |
| `slds-gutters` | Add padding to grid columns |
| `slds-gutters_direct` | Add padding only to direct children |
| `slds-grid_reverse` | Reverse the order of grid items |
| `slds-grid_vertical` | Stack grid items vertically |
| `slds-grid_vertical-reverse` | Stack grid items vertically in reverse |
| `slds-grid_frame` | Create a full-height grid |

### Sizing
Control the width sizing of an element.

#### Fractional Sizing

| Class | Description | Width |
|-------|-------------|-------|
| `slds-size_1-of-1` | Full width | 100% |
| `slds-size_1-of-2` | Half width | 50% |
| `slds-size_1-of-3` | One third | 33.33% |
| `slds-size_2-of-3` | Two thirds | 66.66% |
| `slds-size_1-of-4` | One quarter | 25% |
| `slds-size_3-of-4` | Three quarters | 75% |
| `slds-size_1-of-5` | One fifth | 20% |
| `slds-size_2-of-5` | Two fifths | 40% |
| `slds-size_3-of-5` | Three fifths | 60% |
| `slds-size_4-of-5` | Four fifths | 80% |
| `slds-size_1-of-6` | One sixth | 16.66% |
| `slds-size_5-of-6` | Five sixths | 83.33% |

#### 12-Column Grid Sizing

| Class | Description | Width |
|-------|-------------|-------|
| `slds-size_1-of-12` | 1 column | 8.33% |
| `slds-size_2-of-12` | 2 columns | 16.66% |
| `slds-size_3-of-12` | 3 columns | 25% |
| `slds-size_4-of-12` | 4 columns | 33.33% |
| `slds-size_5-of-12` | 5 columns | 41.66% |
| `slds-size_6-of-12` | 6 columns | 50% |
| `slds-size_7-of-12` | 7 columns | 58.33% |
| `slds-size_8-of-12` | 8 columns | 66.66% |
| `slds-size_9-of-12` | 9 columns | 75% |
| `slds-size_10-of-12` | 10 columns | 83.33% |
| `slds-size_11-of-12` | 11 columns | 91.66% |
| `slds-size_12-of-12` | 12 columns | 100% |

#### Responsive Sizing
Use responsive prefixes for different screen sizes.

| Prefix | Description |
|--------|-------------|
| `slds-small-size_*` | Small screens and larger |
| `slds-medium-size_*` | Medium screens and larger |
| `slds-large-size_*` | Large screens and larger |
| `slds-x-large-size_*` | Extra large screens and larger |

### Spacing

#### Margin
**Syntax:** `slds-m-{location}_{size}`

**Locations:** `top`, `left`, `bottom`, `right`, `horizontal`, `vertical`, `around`

**Sizes:** `none`, `xxx-small`, `xx-small`, `x-small`, `small`, `medium`, `large`, `x-large`, `xx-large`

| Class | Description |
|-------|-------------|
| `slds-m-top_small` | Small margin on top |
| `slds-m-bottom_medium` | Medium margin on bottom |
| `slds-m-left_large` | Large margin on left |
| `slds-m-right_x-large` | Extra large margin on right |
| `slds-m-horizontal_small` | Small margin on left and right |
| `slds-m-vertical_medium` | Medium margin on top and bottom |
| `slds-m-around_large` | Large margin on all sides |
| `slds-m-top_none` | Remove top margin |
| `slds-m-around_none` | Remove all margins |

#### Padding
**Syntax:** `slds-p-{location}_{size}`

**Locations:** `top`, `left`, `bottom`, `right`, `horizontal`, `vertical`, `around`

**Sizes:** `none`, `xxx-small`, `xx-small`, `x-small`, `small`, `medium`, `large`, `x-large`, `xx-large`

| Class | Description |
|-------|-------------|
| `slds-p-top_small` | Small padding on top |
| `slds-p-bottom_medium` | Medium padding on bottom |
| `slds-p-left_large` | Large padding on left |
| `slds-p-right_x-large` | Extra large padding on right |
| `slds-p-horizontal_small` | Small padding on left and right |
| `slds-p-vertical_medium` | Medium padding on top and bottom |
| `slds-p-around_large` | Large padding on all sides |
| `slds-p-top_none` | Remove top padding |
| `slds-p-around_none` | Remove all padding |

### Position
Specify how elements show up in the layout.

| Class | Description |
|-------|-------------|
| `slds-is-fixed` | Fixed positioning |
| `slds-is-absolute` | Absolute positioning |
| `slds-is-relative` | Relative positioning |
| `slds-is-static` | Static positioning |

### Media Object
Layout media elements with text content.

| Class | Description |
|-------|-------------|
| `slds-media` | Initialize media object |
| `slds-media__figure` | Media object figure (image/icon) |
| `slds-media__body` | Media object body content |
| `slds-media_center` | Center align media object |
| `slds-media_reverse` | Reverse media object layout |

---

## List Classes

List utility classes manage how lists are ordered and positioned.

### Description List
Align description lists.

| Class | Description |
|-------|-------------|
| `slds-dl_horizontal` | Horizontal description list |
| `slds-dl_inline` | Inline description list |

### Horizontal List
Format spacing, alignment, layout, and borders of horizontal lists.

| Class | Description |
|-------|-------------|
| `slds-list_horizontal` | Horizontal list layout |
| `slds-list_horizontal-space` | Horizontal list with spacing |
| `slds-list_horizontal-label` | Horizontal list with labels |

### Vertical List
Format spacing, alignment, layout, and borders of vertical lists.

| Class | Description |
|-------|-------------|
| `slds-list_vertical` | Vertical list layout |
| `slds-list_dotted` | Vertical list with dots |
| `slds-list_ordered` | Ordered vertical list |
| `slds-list_unordered` | Unordered vertical list |

---

## Styling Classes

Styling utility classes are used to manage the styling of UI elements in SLDS.

### Border
Add borders to elements.

| Class | Description |
|-------|-------------|
| `slds-border_top` | Add top border |
| `slds-border_right` | Add right border |
| `slds-border_bottom` | Add bottom border |
| `slds-border_left` | Add left border |
| `slds-border_none` | Remove all borders |

### Box
Apply borders and spacing to areas of content.

| Class | Description |
|-------|-------------|
| `slds-box` | Provides 1rem base padding and borders |
| `slds-box_x-small` | Box with extra small padding |
| `slds-box_small` | Box with small padding |
| `slds-box_large` | Box with large padding |

### Typography
**Syntax:** `slds-text-{element}_{size}`

**Elements:** `body`, `heading`

**Sizes:** `small`, `medium`, `large`

| Class | Description |
|-------|-------------|
| `slds-text-body_small` | Small body text |
| `slds-text-body_regular` | Regular body text |
| `slds-text-body_medium` | Medium body text |
| `slds-text-heading_small` | Small heading text |
| `slds-text-heading_medium` | Medium heading text |
| `slds-text-heading_large` | Large heading text |
| `slds-text-color_default` | Default text color |
| `slds-text-color_weak` | Weak text color |
| `slds-text-color_error` | Error text color |
| `slds-text-color_success` | Success text color |
| `slds-text-color_warning` | Warning text color |
| `slds-text-font_monospace` | Monospace font |
| `slds-text-transform_uppercase` | Uppercase text |
| `slds-text-transform_lowercase` | Lowercase text |
| `slds-text-transform_capitalize` | Capitalize text |

### Text Truncation
Manage dynamic or unpredictable text lengths.

| Class | Description |
|-------|-------------|
| `slds-truncate` | Truncate text with ellipsis |
| `slds-truncate_container_75` | Truncate at 75% of container |
| `slds-truncate_container_50` | Truncate at 50% of container |
| `slds-truncate_container_25` | Truncate at 25% of container |

### Line Clamp
Manage where multi-line text will truncate.

| Class | Description |
|-------|-------------|
| `slds-line-clamp` | Enable line clamping |
| `slds-line-clamp_x-small` | Clamp to 2 lines |
| `slds-line-clamp_small` | Clamp to 3 lines |
| `slds-line-clamp_medium` | Clamp to 5 lines |

### Hyphenation
Control how words break within a block of text.

| Class | Description |
|-------|-------------|
| `slds-hyphenate` | Enable hyphenation |
| `slds-no-hyphenate` | Disable hyphenation |

---

## Component Classes

Pre-built SLDS component classes for common UI elements.

### Buttons
Button component classes for different styles and states.

#### Base Button Classes

| Class | Description |
|-------|-------------|
| `slds-button` | Base button class |
| `slds-button_neutral` | Neutral button style |
| `slds-button_brand` | Brand button style |
| `slds-button_destructive` | Destructive button style |
| `slds-button_success` | Success button style |
| `slds-button_outline-brand` | Outline brand button |
| `slds-button_inverse` | Inverse button for dark backgrounds |

#### Icon Buttons

| Class | Description |
|-------|-------------|
| `slds-button_icon` | Icon-only button |
| `slds-button_icon-bare` | Bare icon button |
| `slds-button_icon-border` | Icon button with border |
| `slds-button_icon-border-filled` | Icon button with filled border |
| `slds-button_icon-container` | Icon button container |
| `slds-button_icon-small` | Small icon button |
| `slds-button_icon-x-small` | Extra small icon button |
| `slds-button_icon-xx-small` | Extra extra small icon button |

#### Button Groups

| Class | Description |
|-------|-------------|
| `slds-button_stretch` | Full-width button |
| `slds-button_first` | First button in a group |
| `slds-button_middle` | Middle button in a group |
| `slds-button_last` | Last button in a group |

### Cards
Card component classes for content containers.

| Class | Description |
|-------|-------------|
| `slds-card` | Base card container |
| `slds-card__header` | Card header section |
| `slds-card__body` | Card body section |
| `slds-card__body_inner` | Inner card body with padding |
| `slds-card__footer` | Card footer section |
| `slds-card__footer-action` | Card footer action area |
| `slds-card_boundary` | Card with border |

### Forms
Form component classes for inputs and form elements.

#### Form Structure

| Class | Description |
|-------|-------------|
| `slds-form-element` | Base form element wrapper |
| `slds-form-element__label` | Form element label |
| `slds-form-element__control` | Form element control wrapper |
| `slds-form-element__help` | Form element help text |
| `slds-form-element__icon` | Form element icon |

#### Input Types

| Class | Description |
|-------|-------------|
| `slds-input` | Base input field |
| `slds-textarea` | Textarea field |
| `slds-select` | Select dropdown |
| `slds-checkbox` | Checkbox input |
| `slds-radio` | Radio button input |
| `slds-checkbox_faux` | Custom checkbox styling |
| `slds-radio_faux` | Custom radio button styling |
| `slds-checkbox_button` | Button-style checkbox |
| `slds-radio_button` | Button-style radio button |

#### Form Layouts

| Class | Description |
|-------|-------------|
| `slds-form-element_stacked` | Stacked form element layout |
| `slds-form-element_horizontal` | Horizontal form element layout |
| `slds-form-element_compound` | Compound form element |

#### Form States

| Class | Description |
|-------|-------------|
| `slds-has-error` | Form element with error state |
| `slds-is-required` | Required form element indicator |

### Modals
Modal component classes for dialog overlays.

| Class | Description |
|-------|-------------|
| `slds-modal` | Base modal container |
| `slds-modal__container` | Modal content container |
| `slds-modal__header` | Modal header section |
| `slds-modal__content` | Modal content area |
| `slds-modal__footer` | Modal footer section |
| `slds-modal__close` | Modal close button |
| `slds-modal_large` | Large modal size |
| `slds-modal_medium` | Medium modal size |
| `slds-modal_small` | Small modal size |
| `slds-backdrop` | Modal backdrop overlay |
| `slds-backdrop_open` | Open backdrop state |

### Data Tables
Data table component classes for tabular data.

| Class | Description |
|-------|-------------|
| `slds-table` | Base table |
| `slds-table_bordered` | Table with borders |
| `slds-table_striped` | Striped table rows |
| `slds-table_fixed-layout` | Fixed table layout |
| `slds-table_resizable-cols` | Resizable table columns |
| `slds-table_edit` | Editable table |
| `slds-th__action` | Table header action |
| `slds-th__action-button` | Table header action button |
| `slds-cell-edit` | Editable table cell |
| `slds-cell-buffer_left` | Left buffer for table cell |
| `slds-cell-buffer_right` | Right buffer for table cell |
| `slds-is-sortable` | Sortable table column |
| `slds-is-sorted` | Currently sorted column |
| `slds-is-sorted_asc` | Ascending sort indicator |
| `slds-is-sorted_desc` | Descending sort indicator |

### Icons
Icon component classes and usage guidelines.

#### Icon Types
- **Utility Icons:** Simple, single-colored icons for actions (`utility:add`, `utility:edit`)
- **Standard Icons:** Icons for Salesforce objects (`standard:account`, `standard:contact`)
- **Custom Icons:** Custom object icons (`custom:custom1`, `custom:custom2`)
- **Doctype Icons:** Document type icons (`doctype:pdf`, `doctype:excel`)
- **Action Icons:** Touch-optimized action icons (`action:call`, `action:email`)

#### Icon Classes

| Class | Description |
|-------|-------------|
| `slds-icon` | Base icon class |
| `slds-icon_xx-small` | Extra extra small icon (12px) |
| `slds-icon_x-small` | Extra small icon (16px) |
| `slds-icon_small` | Small icon (20px) |
| `slds-icon_medium` | Medium icon (24px) |
| `slds-icon_large` | Large icon (32px) |
| `slds-icon_container` | Icon container with background |
| `slds-icon-text-default` | Default icon color |
| `slds-icon-text-warning` | Warning icon color |
| `slds-icon-text-error` | Error icon color |
| `slds-icon-text-success` | Success icon color |
| `slds-icon-text-light` | Light icon color |

### Tabs
Tab component classes for navigation.

| Class | Description |
|-------|-------------|
| `slds-tabs_default` | Default tab container |
| `slds-tabs_scoped` | Scoped tab container |
| `slds-tabs__nav` | Tab navigation list |
| `slds-tabs__item` | Individual tab item |
| `slds-tabs__link` | Tab link |
| `slds-tabs__content` | Tab content area |
| `slds-is-active` | Active tab state |
| `slds-has-focus` | Focused tab state |
| `slds-vertical-tabs` | Vertical tab layout |
| `slds-vertical-tabs__nav` | Vertical tab navigation |
| `slds-vertical-tabs__content` | Vertical tab content |

### Notifications
Toast and notification component classes.

| Class | Description |
|-------|-------------|
| `slds-notify` | Base notification |
| `slds-notify_alert` | Alert notification |
| `slds-notify_toast` | Toast notification |
| `slds-theme_info` | Info notification theme |
| `slds-theme_success` | Success notification theme |
| `slds-theme_warning` | Warning notification theme |
| `slds-theme_error` | Error notification theme |
| `slds-notify__content` | Notification content area |
| `slds-notify__close` | Notification close button |

### Navigation
Navigation component classes.

| Class | Description |
|-------|-------------|
| `slds-nav` | Base navigation |
| `slds-nav_vertical` | Vertical navigation |
| `slds-nav__link` | Navigation link |
| `slds-nav__item` | Navigation item |
| `slds-breadcrumb` | Breadcrumb navigation |
| `slds-breadcrumb__item` | Breadcrumb item |
| `slds-breadcrumb__link` | Breadcrumb link |
| `slds-pagination` | Pagination component |
| `slds-pagination__item` | Pagination item |

### Progress Indicators
Progress indicator component classes.

| Class | Description |
|-------|-------------|
| `slds-progress` | Base progress indicator |
| `slds-progress-bar` | Progress bar |
| `slds-progress-bar__value` | Progress bar value |
| `slds-progress-ring` | Circular progress ring |
| `slds-progress-ring__progress` | Progress ring progress |
| `slds-spinner` | Loading spinner |
| `slds-spinner_brand` | Brand colored spinner |
| `slds-spinner_inverse` | Inverse spinner |
| `slds-spinner_small` | Small spinner |
| `slds-spinner_medium` | Medium spinner |
| `slds-spinner_large` | Large spinner |

---

## Usage Examples

### Basic Grid Layout
```html
<div class="slds-grid slds-gutters">
  <div class="slds-col slds-size_1-of-3">
    <div class="slds-box">Column 1</div>
  </div>
  <div class="slds-col slds-size_2-of-3">
    <div class="slds-box">Column 2</div>
  </div>
</div>
```

### Responsive Grid
```html
<div class="slds-grid slds-wrap">
  <div class="slds-col slds-size_1-of-1 slds-medium-size_1-of-2 slds-large-size_1-of-3">
    <div class="slds-p-around_medium">Responsive Column</div>
  </div>
</div>
```

### Card Component
```html
<div class="slds-card">
  <div class="slds-card__header">
    <h2 class="slds-text-heading_small">Card Title</h2>
  </div>
  <div class="slds-card__body slds-card__body_inner">
    <p>Card content goes here</p>
  </div>
  <div class="slds-card__footer">
    <button class="slds-button slds-button_brand">Action</button>
  </div>
</div>
```

### Form Element
```html
<div class="slds-form-element">
  <label class="slds-form-element__label" for="input-id">Label</label>
  <div class="slds-form-element__control">
    <input class="slds-input" type="text" id="input-id" />
  </div>
</div>
```

---

## Best Practices

1. **Use Utility Classes First:** Start with utility classes for spacing, sizing, and alignment before creating custom CSS.

2. **Responsive Design:** Always consider mobile-first design and use responsive sizing classes.

3. **Consistent Spacing:** Use the SLDS spacing scale (none, xxx-small through xx-large) for consistent spacing.

4. **Component Structure:** Follow SLDS component patterns for consistent user experience.

5. **Accessibility:** SLDS components are built with accessibility in mind - maintain these patterns in custom implementations.

6. **Design Tokens:** Use SLDS design tokens for colors, fonts, and spacing to maintain consistency.

---

This comprehensive guide provides a Tailwind-style organization of SLDS classes, making it easier for developers to find and use the appropriate classes for their Lightning Web Components.