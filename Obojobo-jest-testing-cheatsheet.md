# Jest Cheats

## Dealing with setTimeout/setInterval

```js
jest.useFakeTimers()

describe('MyTest', () => {
	test('A test', () => {
		// ...

		jest.runAllTimers()

		// setInterval / setTimeout / etc functions have now completed
	})
})
```

## Mocking one part of a library

### Slate example

```js
// Some file example:
import { Transforms, Editor, Node } from 'slate'

// Test file (Need to mock Transforms only from the slate package):
jest.mock('slate', () => ({
	...jest.requireActual('slate'),
	Transforms: {
		insertNodes: jest.fn(),
		removeNodes: jest.fn(),
		wrapNodes: jest.fn(),
	},
}))
```

### Obojobo package example

```js
jest.mock('obojobo-document-engine/src/scripts/viewer', () => ({
	...jest.requireActual('obojobo-document-engine/src/scripts/viewer').default,
	util: {
		...jest.requireActual('obojobo-document-engine/src/scripts/viewer').default.util,
		NavUtil: {
			getNavLabelForModel: () => 'mock-nav-label',
		},
	},
}))
```

## Resetting the mocks for every test

```js
describe('MyTest', () => {
	beforeEach(() => {
		jest.clearAllMocks()
	})
})
```

## Syntax for test.each

```js
describe('withProtocol', () => {
	test.each`
		input  | output
		${'a'} | ${'b'}
		${'c'} | ${'d'}
	`('myFunction("$input") = "$output"', ({ input, output }) => {
		expect(myFunction(input)).toBe(output)
	})
})
```

## Syntax for a component snapshot test

```js
import renderer from 'react-test-renderer'

describe('MyComponent', () => {
	test('MyComponent renders as expected', () => {
		const props = {
			/* ... */
		}
		const component = renderer.create(<MyComponent {...props} />)
		const tree = component.toJSON()
		expect(tree).toMatchSnapshot()
	})
})
```

## Mocking a method on `document`

```js
// Mock document.activeElement:
const origActiveElement = document.activeElement
const mockEl = {
	/*...*/
}
Object.defineProperty(document, 'activeElement', {
	value: mockEl,
	enumerable: true,
	configurable: true,
})

// Your test code here...

// Restore overrides:
Object.defineProperty(document, 'activeElement', {
	value: origActiveElement,
})
```

> Same applies with mocking a method on window, although use `global`: `Object.defineProperty(global, 'method'`)

## Mocking console

```js
import mockConsole from 'jest-mock-console'

describe('SomeTest', () => {
	let restoreConsole

	beforeEach(() => {
		restoreConsole = mockConsole('error')
	})

	afterEach(() => {
		restoreConsole()
	})

	test('console test', () => {
		// Some testing code here...

		expect(console.error).toHaveBeenCalled()
	})
})
```

## Spying on a component method to see how it was called

```js
const spy = jest.spyOn(MyComponent.prototype, 'someFunction')

// ...

expect(spy).toHaveBeenCalledWith(/* ... */)

// ...

spy.mockRestore() // Important, otherwise other tests will be impacted
```

## Dealing with dates

### Don't care what the value is

```js
expect(value).toBe(expect.any(Date))
```

### Override all dates

```js
jest.useFakeTimers('modern')
jest.setSystemTime(new Date(2020, 0, 1))

// ...

jest.useRealTimers()
```

### Force value for Date.now

```js
const dateSpy = jest.spyOn(Date, 'now').mockReturnValueOnce(1000)

//...

dateSpy.mockRestore()
```

## Test that an error was thrown

```js
expect(() => {
	someMethod()
}).toThrow('Some error message')
```

> And use `.not.toThrow()` to check that an error **wasn't** thrown

## Test that an error was thrown in an async function

```js
test('some test', async () => {
	try {
		await SomeMethod()
	} catch(e) {
		expect(e).toEqual(Error('someErrorMessage')
	}

	expect.assertions(1)
})
```

# `react-test-renderer` Cheats

## Calling a method on a component with `react-test-renderer`

```js
const component = renderer.create(<MyComponent />)
component.getInstance().someMethod()
```

## Finding a component

```js
const component = renderer.create(<MyComponent />)
const inputEl = component.root.findByType(MyButtonComponent)
```

## Finding a node based on its tag name

```js
const component = renderer.create(<MyComponent />)
const inputEl = component.root.findByType('input')
```

> Example for finding more than one:

```js
const component = renderer.create(<MyComponent />)
const el = component.root.findAllByType('input')[0]
```

## Finding a node based on its attributes (where there's only one match)

```js
const component = renderer.create(<MyComponent />)
const el = component.root.findByProps({ className: 'expected-class-name' })
```

## Finding a node based on its attributes (where there's several matches)

```js
const component = renderer.create(<MyComponent />)
const el = component.root.findAllByProps({ className: 'expected-class-name' })[0]
```

## Testing properties on the node

```js
const component = renderer.create(<MyComponent />)
const inputEl = component.root.findByType('input')
expect(inputEl.props.value).toBe('some-value')
```

## Simulating DOM events

```js
const component = renderer.create(<MyComponent />)
const buttonEl = component.root.findByType('button')

// Instead of simulating a click, like with enzyme,
// simply call the method that the click would call
buttonEl.props.onClick()
```

## Calling a method on a class Component without `react-test-renderer`

```js
// MyComponent.js:
default class MyComponent extends React.Component {
	// ...

	someMethod() {
		if(this.state.alpha) {
			this.beta(123)
			return true
		}

		return false
	}

	// ...
}

// MyComponent.test.js
describe('MyComponent', () => {
	test('someMethod calls beta and returns expected values', () => {
		// ...

		const thisValue = {
			state: {
				alpha: true,
				beta: jest.fn()
			}
		}

		expect(MyComponent.prototype.someMethod.bind(thisValue)()).toBe(true)
		expect(thisValue.state.beta).toHaveBeenCalledWith(123)

		// ... Further tests here
	})
})
```

## Testing the props set on a mocked component

```js
// my-component.js:
export default ({title}) => {
	return <div><SomeOtherComponent title={title} /></div>
}

// my-component.test.js
jest.mock('some-other-component', () => ({
	default: props => (
		<div {...props} className="some-other-component">
			some-other-component
		</div>
	)
}))

describe('MyComponent', () => {
	test('Example test', () => {
		const component = renderer.create(<MyComponent title="123" />)

		expect(component.root.findByProps({ className: 'some-other-component' }).props.title).toBe("123")
	})
})
```

# `enzyme` Cheats

## Setting component state

```js
const component = mount(<MyComponent />)
component.setState({ someProperty:'someValue' })
```

## Calling a method on a component with `enzyme`

```js
const component = mount(<MyComponent />)
component.instance().someMethod()
```

## Finding a node based on its tag name

```js
const component = mount(<MyComponent />)
const inputEl = component.find('input').at(0)
```

## Finding a node based on its attributes

```js
const component = mount(<MyComponent />)
const inputEl = component.find('.expected-class-name').at(0)
```

## Testing properties on the node

```js
const component = mount(<MyComponent />)
const inputEl = component.find('input').at(0)
expect(inputEl.props().value).toBe('some-value')
```

## Simulating DOM events

```js
const component = mount(<MyComponent />)
const buttonEl = component.find('button').at(0)
buttonEl.simulate('click')
```

# Obojobo specific cheats

## Mocking methods on Common.Registry

```js
import Common from 'src/scripts/common'

describe('MyTest', () => {
	test('a test', () => {
		// ...

		jest.spyOn(Common.Registry, 'getItemForType').mockReturnValue({
			plugins: {
				decorate: () => [
					{
						placeholder: 'Type your label here',
						anchor: { path: [0, 0], offset: 0 },
						focus: { path: [0, 0], offset: 0 },
					},
				],
			},
		})

		// ...
	})
})
```

## Mocking an Editor component

> You may need to add or remove mocks based on what your component uses

```js
import React from 'react'
import renderer from 'react-test-renderer'
import { ReactEditor } from 'slate-react'
import { Editor, Transforms } from 'slate'

import MyComponent from './editor-component'

jest.mock('slate-react', () => ({
	ReactEditor: { findPath: jest.fn().mockReturnValue('mock-path') },
}))
jest.mock('slate', () => ({
	Editor: {
		withoutNormalizing: (editor, cb) => {
			cb()
		},
		nodes: jest.fn(),
		// etc...
	},
	Transforms: {
		setNodes: jest.fn(),
		insertNodes: jest.fn(),
		// etc...
	},
}))
jest.mock(
	'obojobo-document-engine/src/scripts/oboeditor/components/node/with-slate-wrapper',
	() => (item) => item
)
jest.mock(
	'obojobo-document-engine/src/scripts/oboeditor/components/node/editor-component',
	() => (props) => <div>{props.children}</div>
)

describe('MyComponent Editor Node', () => {
	beforeEach(() => {
		jest.clearAllMocks()
	})

	test('MyComponent renders as expected', () => {
		const props = {
			editor: {},
			element: {
				content: {
					/*...*/
				},
			},
			/* ... */
		}
		const component = renderer.create(<MyComponent {...props} />)
		const tree = component.toJSON()
		expect(tree).toMatchSnapshot()
	})

	// More tests here...
})
```

## Mocking debounce

```js
jest.mock('obojobo-document-engine/src/scripts/common/util/debounce', () => (ms, fn) => fn)
```

## Mocking shuffle

```js
jest.mock('obojobo-document-engine/src/scripts/common/util/shuffle', () => (a) => a)
```

## Mocking Math.Random

```js
const spy = jest.spyOn(Math, 'random').mockReturnValue(0)

// ...

spy.mockRestore()
```
