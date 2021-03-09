# Slate cheatsheet

## Get the path of a slate node

```js
const path = ReactEditor.findPath(props.editor, props.element)
```

## Update the content properties of a node

```js
const path = ReactEditor.findPath(props.editor, props.element)

Transforms.setNodes(
	props.editor,
	{
		content: {
			...props.element.content,
			someUpdatedProperty: 'newValue',
		},
	},
	{ at: path }
)
```

## Get a parent node

```js
const [parent, parentPath] = Editor.parent(
	props.editor,
	ReactEditor.findPath(props.editor, props.element)
)
```

This should also work, but I haven't tried it!

```js
const [parent, parentPath] = Editor.above(props.editor, { at: path })
```

## Get a sibling node

(I haven't tried this)

```js
const sibling = Editor.next(editor, { at: path })
```

## Get all the parent nodes

(I haven't tried this)

```js
const parentAndParentPaths = [
	...Editor.levels(props.editor, {
		at: ReactEditor.findPath(props.editor, props.element),
		reverse: true,
	}),
]
```

## Append a node

```js
const path = ReactEditor.findPath(props.editor, props.element)

Transforms.insertNodes(
	props.editor,
	{
		type: 'ObojoboDraft.Chunks.SomeNode',
		content: { someProperty: 'someValue' },
		children: [
			{
				type: 'ObojoboDraft.Chunks.SomeNode',
				subtype: 'ObojoboDraft.Chunks.SomeNode.SomeChildNode',
				content: { someOtherProperty: 'someValue' },
				children: [{ text: '' }],
			},
		],
	},
	{ at: path.concat(props.element.children.length) }
)
```

## Set the text selection

> In this example we're selecting the contents of a given node

```js
const path = ReactEditor.findPath(editor, node)
const start = Editor.start(editor, path)
const end = Editor.end(editor, path)

Transforms.setSelection(editor, {
	focus: start,
	anchor: end,
})
```

## Grab the selected nodes

> This example looks for text line nodes, you may want to tweak as needed

```js
const nodeRange = Editor.range(editor, path)

// Get only the Element children of the current node that are in the current selection
const list = Array.from(
	Editor.nodes(editor, {
		at: Range.intersection(editor.selection, nodeRange),
		match: (child) => child.subtype === TEXT_LINE_NODE,
	})
)
```

As an example of iterating over these nodes,

```js
for (const [child, path] of list) {
	Transforms.setNodes(
		editor,
		{ content: { ...child.content, indent: Math.min(child.content.indent + 1, 20) } },
		{ at: path }
	)
}
```
