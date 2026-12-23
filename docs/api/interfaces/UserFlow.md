[**@puppeteer/replay**](../README.md)

---

[@puppeteer/replay](../README.md) / UserFlow

# Interface: UserFlow

Defined in: [Schema.ts:285](https://github.com/puppeteer/replay/blob/main/src/Schema.ts#L285)

## Properties

### selectorAttribute?

> `optional` **selectorAttribute?**: `string`

Defined in: [Schema.ts:299](https://github.com/puppeteer/replay/blob/main/src/Schema.ts#L299)

The name of the attribute to use to generate selectors instead of regular
CSS selectors. For example, specifying `data-testid` would generate the
selector `[data-testid=value]` for the element `<div data-testid=value>`.

---

### steps

> **steps**: [`Step`](../type-aliases/Step.md)[]

Defined in: [Schema.ts:300](https://github.com/puppeteer/replay/blob/main/src/Schema.ts#L300)

---

### timeout?

> `optional` **timeout?**: `number`

Defined in: [Schema.ts:293](https://github.com/puppeteer/replay/blob/main/src/Schema.ts#L293)

Timeout in milliseconds.

---

### title

> **title**: `string`

Defined in: [Schema.ts:289](https://github.com/puppeteer/replay/blob/main/src/Schema.ts#L289)

Human-readble title describing the recorder user flow.
