- [x] `color_button` affects: 
  - [x] `background-color` and `border-color` of `.cui__button--primary`
  - [x] `background-color` and `border-color` of `.cui__button--secondary`
  - [ ] `background-color` of `.cui__promo-label`

- [x] `color_button_text` affects: 
  - [x] `color` of `.cui__button--primary`
  - [x] `color` of `.cui__button--secondary:hover` (through `.cui__button__label--alt`)
  - [ ] `color` of `.cui__promo-label`

- [x] `color_checkbox` affects:
  - [x] `background-color` and `border-color` of `.cui__dropdown--radio:not(.is-disabled) .cui__dropdown--radio__option:before` (through `.cui__dropdown--radio__option__bullet`)
  - [x] `background-color` and `border-color` of `.cui__switch.is-checked:not(.is-disabled):before` (through `.cui__switch__bullet`)
  - [x] `background-color` and `border-color` of `*:not(.is-disabled) .cui__switch-multiple__option.is-selected:before` (through `.cui__switch__bullet`)

- [x] `color_checkbox_checkmark` affects:
  - [x] `background-color` and `border-color` of `.cui__dropdown--radio:not(.is-disabled) .cui__dropdown--radio__option:after` (through `.cui__dropdown--radio__option__bullet__checkmark`)
  - [x] `background-color` and `border-color` of `.cui__switch.is-checked:not(.is-disabled):after`  (through `.cui__switch__bullet__checkmark`)
  - [x] `fill` of `*:not(.is-disabled) .cui__switch.is-checked:after`  (through `.cui__switch__bullet__checkmark`)
  - [x] `background-color` and `border-color` of `*:not(.is-disabled) .cui__switch-multiple__option.is-selected:after`  (through `.cui__switch__bullet__checkmark`)
  - [x] `fill` of `*:not(.is-disabled) .cui__switch-multiple__option.is-selected:after`  (through `.cui__switch__bullet__checkmark`)

- [ ] `color_text`affects:
  - [ ] `color` of `:not(.is-disabled) .cui__dropdown--native__label`
  - [ ] `color` of `:not(.is-disabled) .cui__dropdown--native__current-option`
  - [ ] `color` of `:not(.is-disabled):not(.is-error):not(.is-warning).is-selected .cui__dropdown--native__label` with opacity
  - [ ] `color` of `:not(.is-disabled) .cui__dropdown--radio__option`
  - [ ] `color` of `:not(.is-disabled):not(.is-error):not(.is-warning) .cui__field__label` with opacity
  - [ ] `color` of `:not(.is-disabled) .cui__field__input`
  - [ ] `color` of `:not(.is-disabled):not(.is-error):not(.is-warning) .cui__input__label` with opacity
  - [ ] `color` of `:not(.is-disabled) .cui__input__input`
  - [x] `color` of `.cui__preview__title`
  - [x] `color` of `.cui__preview__content`
  - [x] `color` of `.cui__selector--direct__label`
  - [x] `color` of `.cui__switch:not(.is-error):not(.is-disabled)`
  - [ ] `color` of `:not(.is-disabled) .cui__switch--multiple__option__heading`
  - [x] `color` of `.cui__paragraph--primary:not(.blue):not(.white)`
  - [ ] `color` of `.cui__amount-text`
  - [ ] `color` of `.cui__tooltip.border`

- [ ] `color_header` affects:
  - [ ] `color` of `.cui__title--primary:not(.blue):not(.white)`
  - [ ] `color` of `.cui__title--secondary:not(.blue):not(.white)`
  - [ ] `color` of `.cui__subtitle:not(.blue):not(.white)`

- [ ] `color_link` affects:
  - [x] `color` of `.cui__preview__footer__link`
  - [x] `text-underline` of `.cui__preview__footer__link:hover`
  - [x] `text-underline` of `.cui__preview__footer__link:focus`
  - [x] `text-underline` of `.cui__preview__footer__link:active`
  - [ ] `color` of `.cui__selector--direct__value`
  - [ ] `text-underline` of `.cui__selector--direct__value:hover`
  - [ ] `text-underline` of `.cui__selector--direct__value:focus`
  - [ ] `text-underline` of `.cui__selector--direct__value:active`
  - [ ] `color` of `.cui__link:not(.black):not(.white)`
  - [ ] `text-decoration` of `.cui__link:not(.black):not(.white):hover`
  - [ ] `text-decoration` of `.cui__link:not(.black):not(.white):focus`
  - [ ] `text-decoration` of `.cui__link:not(.black):not(.white):active`

- [ ] `color_border` affects:
  - [ ] `border-color` of `.cui__dropdown--native:not(.is-disabled):not(.is-error):not(.is-warning)`
  - [ ] `border-color` of `.cui__dropdown--radio:not(.is-disabled)`
  - [ ] `border-color` of `.cui__field:not(.is-disabled):not(.is-error):not(.is-warning)`
  - [ ] `fill` of `:not(.is-disabled):not(.is-error):not(.is-warning) .cui__field--icon__icon__fill`
  - [ ] `stroke` of `:not(.is-disabled):not(.is-error):not(.is-warning) .cui__field--icon__icon__stroke`
  - [ ] `border-color` of `.cui__input:not(.is-disabled):not(.is-error):not(.is-warning)`
  - [ ] `fill` of `:not(.is-disabled):not(.is-error):not(.is-warning) .cui__input--icon__icon__fill`
  - [ ] `stroke` of `:not(.is-disabled):not(.is-error):not(.is-warning) .cui__input--icon__icon__stroke`
  - [ ] `border-color` of `.cui__switch--multiple:not(.is-disabled):not(.borderless)`
  - [ ] `border-color` of `.cui__tooltip.border`
  - [ ] `border-color` of `.cui__selector--direct__item`

- [ ] `color_border_selected` affects:
  - [ ] `border-color` of `.cui__dropdown--native:not(.is-error):not(.is-warning):hover`
  - [ ] `border-color` of `.cui__dropdown--native:not(.is-error):not(.is-warning).is-focused`
  - [ ] `box-shadow` of `.cui__dropdown--native.is-focused:not(.is-error):not(.is-warning)`
  - [ ] `border-color` of `.cui__dropdown--radio:not(.borderless):hover`
  - [ ] `border-color` of `.cui__field:not(.is-error):not(.is-warning):hover`
  - [ ] `border-color` of `.cui__field:not(.is-error):not(.is-warning).is-focused`
  - [ ] `box-shadow` of `.cui__field.is-focused:not(.is-error):not(.is-warning)`
  - [ ] `fill` of `.cui__field:not(.is-error):not(.is-warning):hover .cui__field--icon__icon__fill` (if possible)
  - [ ] `fill` of `.cui__field.is-focused:not(.is-error):not(.is-warning) .cui__field--icon__icon__fill`
  - [ ] `stroke` of `.cui__field:not(.is-error):not(.is-warning):hover .cui__field--icon__icon__stroke` (if possible)
  - [ ] `stroke` of `.cui__field.is-focused:not(.is-error):not(.is-warning) .cui__field--icon__icon__stroke`
  - [ ] `border-color` of `.cui__input:not(.is-error):not(.is-warning):hover`
  - [ ] `border-color` of `.cui__input:not(.is-error):not(.is-warning).is-focused`
  - [ ] `fill` of `.cui__input:not(.is-error):not(.is-warning):hover .cui__input--icon__icon__fill` (if possible)
  - [ ] `fill` of `.cui__input.is-focused:not(.is-error):not(.is-warning) .cui__input--icon__icon__fill`
  - [ ] `stroke` of `.cui__input:not(.is-error):not(.is-warning):hover .cui__input--icon__icon__stroke` (if possible)
  - [ ] `stroke` of `.cui__input.is-focused:not(.is-error):not(.is-warning) .cui__input--icon__icon__stroke`
  - [x] `border-color` of `.cui__preview:hover` through `.cui__preview__border--selected` in combination with `.cui__preview__border`
  - [ ] `border-color` of `.cui__selector--direct__item:hover` (if possible)
  - [ ] `border-color` of `.cui__switch--multiple:not(.is-disabled):not(.borderless):hover` (if possible)

- [ ] `radius_border` affects:
  - [ ] `border-radius` of `.cui__button--primary`
  - [ ] `border-radius` of `.cui__button--secondary`
  - [ ] `border-radius` of `.cui__dropdown--native`
  - [ ] `border-radius` of `.cui__dropdown--radio`
  - [ ] `border-radius` of `.cui__field`
  - [ ] `border-radius` of `.cui__field--icon`
  - [ ] `border-radius` of `.cui__preview`
  - [ ] `border-radius` of `.cui__switch--multiple`
  - [ ] `border-radius` of `.cui__tooltip`

- [ ] `color_details` affects:
  - [ ] `fill` and/or `stroke` of `.cui__selector--radio__checkmart` (to be built in CSS Components)
  - [ ] `fill` and/or `stroke` of `.cui__checklist__checkmark`


- [ ] `color_text_secondary` affects:
  - [ ] `color` of `.cui__selector--direct__description`
  - [ ] `color` of `.cui__paragraph--secondary`
  - [ ] `color` of `.cui__paragraph--legal`
  - [ ] `color` of `.cui__text-label`
  - [ ] `color` of `:not(.is-disabled) .cui__switch--multiple__option__description`

**Notes**: 
- The `.cui__segmentedcontrol` is not supported in the dynamic styling.
- "through" means that a stand-in elements was added to be the target of the inline styles since pseudo elements and pseudo classes cannot be overridden with inline styles. The stand-in elements are empty divs with a class that are only used when the `.dynamic-styling` class is available.