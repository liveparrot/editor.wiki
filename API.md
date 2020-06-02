# Base Markdown Class

## Class Variables

`data: any`

`api: any`

`element: HTMLElement`


`_blockType: MarkdownBlockTypes`

> `Data Property`

`_onPressShiftKey: boolean`

> `Data Property`


`_caret: any`

> `Helper`

`__janitor: any`

> `Helper`


## Public Functions

`checkAndParseBlockMarkdown(e: KeyboardEvent): boolean`

Performs some validation rules of whether should parse to a block markdown.

`checkAndParseInlineMarkdown(keyCode: string): boolean`

`checkAndClearMarkdown(keyCode: string): boolean`

`checkAndClearZeroWidthCharacter(element: HTMLElement): boolean`

Removes any zero width special character if found. Use this function in a keyup event.

It manipulated the value of the element by resetting the innerHTML


`parseBlockMarkdown(value?: string, config?: MarkdownParserConfig)`

`parseInlineMarkdown()`

`getActiveElement(): HTMLElement | null`

`getCurrentListItem(childClass: string = `cdx-list__item`): HTMLElement | null`

`getCurrentListItemIndex(listElement: HTMLElement, selectedListItemNode: HTMLElement): number`

`getAccurateCaretPos(): CaretAccuratePosition`

`toggleNeutralCallbacks(e: KeyboardEvent)`

`toggleShiftKey(e: KeyboardEvent)`

`moveCursorToEnd(el: HTMLElement)`

`drawDefaultView(): HTMLElement`

Draws the default view of the block container

`resetBlockElement()`

`shouldAddToPreviousList(sanitizedInputHTML: string)`

## Private Functions

`_initView(): HTMLElement`


`_loadFromData(data: any): HTMLElement`

Draws the default view of the block container

`_onBlockFocus()`

When block is focused, the rule of line breaks will need to change accordingly. Not all block type should support line breaks event.

> Line breaks event = Pressing enter and going to the next block of the Editor.

This event should be prevented for some block types such as lists, codes and quotes.

`_onKeyDown(e: KeyboardEvent)`


`_onKeyUp(e: KeyboardEvent)`


`_onBlockKeyUp(e: KeyboardEvent)`


`_onPreCodeKeyDown(e: KeyboardEvent)`


`_onPreCodeKeyUp(e: KeyboardEvent)`


`_onListItemKeyDown(e: KeyboardEvent)`


`_onListItemKeyUp(e: KeyboardEvent)`


`_isMarkdownBlockHeader(keyCode: string): boolean`


`_getCurrentListItemByClass(childClass: string): HTMLElement | null`


`_getElementClassesByTag(tag: string): readonly string[]`


`_setBlockElementTypeByTag(tag: string)`


`__setDefaultConfigurations()`

Initialize default configurations.


`__setDefaultParameters()`

Initialize the default parameters set to the class properties.

`__onDispatchMasterEvent(e: KeyboardEvent)`

Helps to dispatch a custom event that the window/document can subscribe to. This event will be called whenever a `keydown` is started.

# `BaseBlockHelper` Class

## Class Variables

`api: API`

## Public Functions

`moveCursorToEnd(el: HTMLElement)`

`insertAndFocusNewBlock()`

`focusOnBlock({index, setCaretToInitialPositon}: {index: number, setCaretToInitialPositon?: boolean})`

`removeNextBlock()`
