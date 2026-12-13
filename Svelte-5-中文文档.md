# Svelte 5 官方文档（中文版）

> 完整单文件版，按官方原版章节顺序编排。共 108 篇文档，基于 Svelte 5.60.2。


## 目录

- [总览 · Svelte 官方文档（中文版）](#doc-index)
- [简介 · 概览（Overview）](#doc-01-introduction-01-overview)
- [简介 · 快速开始（Getting started）](#doc-01-introduction-02-getting-started)
- [简介 · .svelte 文件（.svelte files）](#doc-01-introduction-03-svelte-files)
- [简介 · .svelte.js 与 .svelte.ts 文件（.svelte.js and .svelte.ts files）](#doc-01-introduction-04-svelte-js-files)
- [简介 · Svelte 文档首页（Svelte）](#doc-01-introduction-index)
- [符文（Runes） · 什么是符文？（What are runes?）](#doc-02-runes-01-what-are-runes)
- [符文（Runes） · \$state（状态符文）](#doc-02-runes-02-state)
- [符文（Runes） · \$derived（派生符文）](#doc-02-runes-03-derived)
- [符文（Runes） · \$effect（副作用符文）](#doc-02-runes-04-effect)
- [符文（Runes） · \$props（属性符文）](#doc-02-runes-05-props)
- [符文（Runes） · \$bindable（可绑定属性符文）](#doc-02-runes-06-bindable)
- [符文（Runes） · \$inspect（检查符文）](#doc-02-runes-07-inspect)
- [符文（Runes） · \$host（宿主符文）](#doc-02-runes-08-host)
- [符文（Runes） · 符文（Runes）](#doc-02-runes-index)
- [模板语法 · 基础标记（Basic markup）](#doc-03-template-syntax-01-basic-markup)
- [模板语法 · {#if ...}（条件块）](#doc-03-template-syntax-02-if)
- [模板语法 · {#each ...}（循环块）](#doc-03-template-syntax-03-each)
- [模板语法 · {#key ...}（键块）](#doc-03-template-syntax-04-key)
- [模板语法 · {#await ...}（异步块）](#doc-03-template-syntax-05-await)
- [模板语法 · {#snippet ...}（代码片段）](#doc-03-template-syntax-06-snippet)
- [模板语法 · {@render ...}（渲染代码片段）](#doc-03-template-syntax-07-render)
- [模板语法 · {@html ...}（原始 HTML）](#doc-03-template-syntax-08-html)
- [模板语法 · {@attach ...}（附加）](#doc-03-template-syntax-09-attach)
- [模板语法 · {@const ...}（局部常量）](#doc-03-template-syntax-10-const)
- [模板语法 · {@debug ...}（调试标签）](#doc-03-template-syntax-11-debug)
- [模板语法 · {let/const ...}（声明标签）](#doc-03-template-syntax-11-declaration-tags)
- [模板语法 · bind:（绑定）](#doc-03-template-syntax-12-bind)
- [模板语法 · use:（动作）](#doc-03-template-syntax-13-use)
- [模板语法 · transition:（过渡指令）](#doc-03-template-syntax-14-transition)
- [模板语法 · in: 与 out:](#doc-03-template-syntax-15-in-and-out)
- [模板语法 · animate:（动画指令）](#doc-03-template-syntax-16-animate)
- [模板语法 · style:（样式指令）](#doc-03-template-syntax-17-style)
- [模板语法 · class（类名）](#doc-03-template-syntax-18-class)
- [模板语法 · await（await 表达式）](#doc-03-template-syntax-19-await-expressions)
- [模板语法 · 模板语法（Template syntax）](#doc-03-template-syntax-index)
- [样式 · 作用域样式（Scoped styles）](#doc-04-styling-01-scoped-styles)
- [样式 · 全局样式（Global styles）](#doc-04-styling-02-global-styles)
- [样式 · 自定义属性（Custom properties）](#doc-04-styling-03-custom-properties)
- [样式 · 嵌套的 \<style> 元素（Nested \<style> elements）](#doc-04-styling-04-nested-style-elements)
- [样式 · 样式（Styling）](#doc-04-styling-index)
- [特殊元素 · <svelte:boundary>（边界）](#doc-05-special-elements-01-svelte-boundary)
- [特殊元素 · <svelte:window>（窗口）](#doc-05-special-elements-02-svelte-window)
- [特殊元素 · <svelte:document>（文档）](#doc-05-special-elements-03-svelte-document)
- [特殊元素 · <svelte:body>（主体）](#doc-05-special-elements-04-svelte-body)
- [特殊元素 · <svelte:head>（头部）](#doc-05-special-elements-05-svelte-head)
- [特殊元素 · <svelte:element>（动态元素）](#doc-05-special-elements-06-svelte-element)
- [特殊元素 · <svelte:options>（组件选项）](#doc-05-special-elements-07-svelte-options)
- [特殊元素 · 特殊元素（Special elements）](#doc-05-special-elements-index)
- [运行时 · Store（存储）](#doc-06-runtime-01-stores)
- [运行时 · 上下文（Context）](#doc-06-runtime-02-context)
- [运行时 · 生命周期钩子（Lifecycle hooks）](#doc-06-runtime-03-lifecycle-hooks)
- [运行时 · 命令式组件 API（Imperative component API）](#doc-06-runtime-04-imperative-component-api)
- [运行时 · 可水合数据（Hydratable data）](#doc-06-runtime-05-hydratable)
- [运行时 · 运行时（Runtime）](#doc-06-runtime-index)
- [其他 · 浏览器特性支持](#doc-07-misc-generated-browser-support-features)
- [其他 · 浏览器支持](#doc-07-misc-generated-browser-support)
- [其他 · 最佳实践（Best practices）](#doc-07-misc-01-best-practices)
- [其他 · 测试（Testing）](#doc-07-misc-02-testing)
- [其他 · TypeScript（类型支持）](#doc-07-misc-03-typescript)
- [其他 · 自定义元素（Custom elements）](#doc-07-misc-04-custom-elements)
- [其他 · 浏览器支持（Browser support）](#doc-07-misc-05-browser-support)
- [其他 · Svelte 4 迁移指南](#doc-07-misc-06-v4-migration-guide)
- [其他 · Svelte 5 迁移指南](#doc-07-misc-07-v5-migration-guide)
- [其他 · 自定义渲染器](#doc-07-misc-08-custom-renderers)
- [其他 · 常见问题](#doc-07-misc-99-faq)
- [其他 · 其他（Misc）](#doc-07-misc-index)
- [参考 · 客户端错误](#doc-98-reference-generated-client-errors)
- [参考 · 客户端警告](#doc-98-reference-generated-client-warnings)
- [参考 · 编译错误](#doc-98-reference-generated-compile-errors)
- [参考 · 编译警告](#doc-98-reference-generated-compile-warnings)
- [参考 · 服务端错误](#doc-98-reference-generated-server-errors)
- [参考 · 服务端警告](#doc-98-reference-generated-server-warnings)
- [参考 · 共享错误](#doc-98-reference-generated-shared-errors)
- [参考 · 共享警告](#doc-98-reference-generated-shared-warnings)
- [参考 · svelte（核心模块）](#doc-98-reference-20-svelte)
- [参考 · svelte/action（动作模块）](#doc-98-reference-21-svelte-action)
- [参考 · svelte/animate（动画模块）](#doc-98-reference-21-svelte-animate)
- [参考 · svelte/attachments（附件模块）](#doc-98-reference-21-svelte-attachments)
- [参考 · svelte/compiler（编译器模块）](#doc-98-reference-21-svelte-compiler)
- [参考 · svelte/easing（缓动模块）](#doc-98-reference-21-svelte-easing)
- [参考 · svelte/events（事件模块）](#doc-98-reference-21-svelte-events)
- [参考 · svelte/legacy（兼容模块）](#doc-98-reference-21-svelte-legacy)
- [参考 · svelte/motion（运动模块）](#doc-98-reference-21-svelte-motion)
- [参考 · svelte/reactivity/window（窗口响应性模块）](#doc-98-reference-21-svelte-reactivity-window)
- [参考 · svelte/reactivity（响应性模块）](#doc-98-reference-21-svelte-reactivity)
- [参考 · svelte/renderer（渲染器模块）](#doc-98-reference-21-svelte-renderer)
- [参考 · svelte/server（服务端模块）](#doc-98-reference-21-svelte-server)
- [参考 · svelte/store（存储模块）](#doc-98-reference-21-svelte-store)
- [参考 · svelte/transition（过渡模块）](#doc-98-reference-21-svelte-transition)
- [参考 · 编译器错误](#doc-98-reference-30-compiler-errors)
- [参考 · 编译器警告](#doc-98-reference-30-compiler-warnings)
- [参考 · 运行时错误](#doc-98-reference-30-runtime-errors)
- [参考 · 运行时警告](#doc-98-reference-30-runtime-warnings)
- [参考 · 参考（Reference）](#doc-98-reference-index)
- [旧版（Legacy） · 概览（Overview）](#doc-99-legacy-00-legacy-overview)
- [旧版（Legacy） · 响应式 let/var 声明（Reactive let/var declarations）](#doc-99-legacy-01-legacy-let)
- [旧版（Legacy） · 响应式 \$: 语句（Reactive \$: statements）](#doc-99-legacy-02-legacy-reactive-assignments)
- [旧版（Legacy） · export let（属性声明）](#doc-99-legacy-03-legacy-export-let)
- [旧版（Legacy） · \$props 与 \$restProps](#doc-99-legacy-04-legacy-props-and-restprops)
- [旧版（Legacy） · on:（事件指令）](#doc-99-legacy-10-legacy-on)
- [旧版（Legacy） · \<slot>（插槽）](#doc-99-legacy-20-legacy-slots)
- [旧版（Legacy） · \$\$slots（插槽检测）](#doc-99-legacy-21-legacy-slots)
- [旧版（Legacy） · <svelte:fragment>（片段容器）](#doc-99-legacy-22-legacy-svelte-fragment)
- [旧版（Legacy） · <svelte:component>（动态组件）](#doc-99-legacy-30-legacy-svelte-component)
- [旧版（Legacy） · <svelte:self>（自引用组件）](#doc-99-legacy-31-legacy-svelte-self)
- [旧版（Legacy） · 命令式组件 API（Imperative component API）](#doc-99-legacy-40-legacy-component-api)
- [旧版（Legacy） · 旧版 API（Legacy APIs）](#doc-99-legacy-index)

---

# <a id="doc-index"></a>Svelte 官方文档（中文版）

Svelte 是一个用于构建 Web 用户界面的组件框架。本中文文档按官方英文原版的章节顺序编排，便于对照查阅。

## 核心要点总结

- 文档基于 Svelte 5.60.2 官方源码翻译。
- 结构与官方原版逐文件、逐章节对应。

---

# <a id="doc-01-introduction-01-overview"></a>概览（Overview）

Svelte 是一个用于构建 Web 用户界面的框架。它使用编译器，把用 HTML、CSS 和 JavaScript 编写的声明式组件……

```svelte

<script>
	function greet() {
		alert('Welcome to Svelte!');
	}
</script>

<button onclick={greet}>click me</button>

<style>
	button {
		font-size: 2em;
	}
</style>
```

……编译成精简、经过深度优化的 JavaScript。

你可以用它构建 Web 上的任何东西，从独立组件到功能完整的全栈应用（借助 Svelte 的配套应用框架 [SvelteKit](../kit)），以及介于两者之间的一切。

这些页面是参考文档。如果你刚接触 Svelte，建议先阅读[交互式教程](/tutorial)，遇到问题时再回到这里查阅。

你也可以在[演练场](/playground)中在线体验 Svelte，或者使用功能更完备的 [StackBlitz](https://sveltekit.new) 环境。



## 核心要点总结

- Svelte 通过编译器把声明式组件转换为精简且高度优化的 JavaScript。
- 组件使用 HTML、CSS、JavaScript 编写，可用于从独立组件到全栈应用的各类场景。
- 全栈应用开发推荐使用配套框架 SvelteKit。
- 本站点是参考文档；初学者应从交互式教程入手，演练场可用于在线试验。

---

# <a id="doc-01-introduction-02-getting-started"></a> 快速开始（Getting started）

我们推荐使用 [SvelteKit](../kit)，它让你[几乎可以构建任何应用](../kit/project-types)。它是 Svelte 团队官方的应用框架，基于 [Vite](https://vite.dev/) 构建。使用以下命令创建新项目：

```sh
npx sv create myapp
cd myapp
npm install
npm run dev
```

即使你还不懂 Svelte 也没关系！暂时可以忽略 SvelteKit 在 Svelte 之上提供的诸多优秀特性，之后再深入研究。

## SvelteKit 的替代方案

你也可以通过 [vite-plugin-svelte](https://github.com/sveltejs/vite-plugin-svelte) 直接在 Vite 中使用 Svelte：运行 `npm create vite@latest` 并选择 `svelte` 选项（或在已有项目中把该插件加入 `vite.config.js`）。这样，`npm run build` 会在 `dist` 目录生成 HTML、JS 和 CSS 文件。大多数情况下，你可能还需要[选择一个路由库](/packages#routing)。

> [!NOTE] Vite 常用于独立构建[单页应用（SPA）](../kit/glossary#SPA)，你同样[可以用 SvelteKit 构建单页应用](../kit/single-page-apps)。

此外还有[适用于其他打包工具的插件](/packages#bundler-plugins)，但我们推荐 Vite。

若要把 Svelte 添加到由非 JavaScript 后端（如 Rails 或 Laravel）提供服务的页面中，请遵循 Vite 的[后端集成指南](https://vite.dev/guide/backend-integration)，并使用 [`mount`](imperative-component-api#mount) 把组件渲染到页面中。

## 编辑器工具

Svelte 团队维护着一个 [VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode)，同时也支持与[各类其他编辑器](https://sveltesociety.dev/collection/editor-support-c85c080efc292a34)和工具的集成。

你还可以通过命令行使用 [`npx sv check`](https://svelte.dev/docs/cli/sv-check) 检查代码。

## 获取帮助

不要在 [Discord 聊天室](/chat)里羞于提问！你也可以在 [Stack Overflow](https://stackoverflow.com/questions/tagged/svelte) 上找到答案。

## 核心要点总结

- 官方推荐使用 SvelteKit（基于 Vite）创建项目，命令为 `npx sv create myapp`。
- 可改用 `vite-plugin-svelte` 直接配合 Vite 使用，此时通常需要另行选择路由库。
- 非 JavaScript 后端可通过 Vite 后端集成指南配合 `mount` 渲染组件。
- 工具链包括 VS Code 扩展、第三方编辑器集成与 `npx sv check` 命令行检查。
- 遇到问题可在 Discord 聊天室或 Stack Overflow 寻求帮助。

---

# <a id="doc-01-introduction-03-svelte-files"></a>.svelte 文件（.svelte files）

组件是 Svelte 应用的基本构建单元。它们写在 `.svelte` 文件中，使用 HTML 的超集。

script、样式和标记这三个部分都是可选的。

```svelte
/// file: MyComponent.svelte
<script module>
	// module-level logic goes here
	// (you will rarely use this)
</script>

<script>
	// instance-level logic goes here
</script>



<style>
	/* styles go here */
</style>
```

## `<script>`

`<script>` 块包含 JavaScript（添加 `lang="ts"` 属性时也可以是 TypeScript），在组件实例创建时运行。在顶层声明（或导入）的变量可以在组件标记中引用。

除了普通 JavaScript 之外，你还可以使用*符文*（rune）来声明[组件属性](\$props)并为组件添加响应性。符文将在下一节介绍。

## `<script module>`

带有 `module` 属性的 `<script>` 标签在模块首次求值时运行一次，而不是为每个组件实例运行。在此块中声明的变量可以在组件的其他地方引用，反之则不行。

```svelte
<script module>
	let total = 0;
</script>

<script>
	total += 1;
	console.log(`instantiated ${total} times`);
</script>
```

你可以从这个块中 `export` 绑定，它们会成为编译后模块的导出项。不能使用 `export default`，因为默认导出就是组件本身。

> [!NOTE] 如果你使用 TypeScript，并把 `module` 块中的这些导出导入到 `.ts` 文件中，请确保编辑器配置让 TypeScript 能识别它们。我们的 VS Code 扩展和 IntelliJ 插件已处理这一点，其他情况下可能需要配置 [TypeScript 编辑器插件](https://www.npmjs.com/package/typescript-svelte-plugin)。

> [!LEGACY]  
> 在 Svelte 4 中，这个 script 标签写作 `<script context="module">`

## `<style>`

`<style>` 块中的 CSS 只作用于该组件。

```svelte
<style>
	p {
		/* this will only affect <p> elements in this component */
		color: burlywood;
	}
</style>
```

更多信息请参阅[样式](scoped-styles)一节。

## 核心要点总结

- 组件写在 `.svelte` 文件中，由可选的 `<script>`、标记和 `<style>` 三部分组成。
- `<script>` 在每次创建组件实例时运行；顶层变量可在标记中引用，并可配合符文声明组件属性。
- `<script module>` 只在模块首次求值时运行一次，其变量可被组件引用，反之不可；可导出绑定但不能 `export default`。
- `<style>` 中的 CSS 默认限定在当前组件作用域内。

---

# <a id="doc-01-introduction-04-svelte-js-files"></a>.svelte.js 与 .svelte.ts 文件（.svelte.js and .svelte.ts files）

除了 `.svelte` 文件之外，Svelte 还会处理 `.svelte.js` 和 `.svelte.ts` 文件。

它们的行为与普通 `.js` 或 `.ts` 模块一样，区别在于可以使用符文。这有助于创建可复用的响应式逻辑，或在应用中共享响应式状态（但请注意，你[不能导出被重新赋值的状态](\$state#Passing-state-across-modules)）。

> [!LEGACY]  
> 这是 Svelte 5 之前不存在的概念

## 核心要点总结

- Svelte 也支持 `.svelte.js` / `.svelte.ts` 文件，行为与普通模块相同但可使用符文。
- 适用于抽取可复用响应式逻辑、跨应用共享响应式状态。
- 不能导出被重新赋值的状态。

---

# <a id="doc-01-introduction-index"></a>Svelte 文档首页（Svelte）

本部分为 Svelte 官方参考文档的简介与快速开始章节。

## 核心要点总结

- 简介（Overview）：Svelte 的定位、能力与学习路径。
- 快速开始（Getting started）：项目创建、SvelteKit 替代方案、编辑器工具与求助渠道。
- `.svelte` 文件：组件的三大组成部分及其作用域规则。
- `.svelte.js` / `.svelte.ts` 文件：在普通模块中使用符文以复用响应式逻辑。

---

# <a id="doc-02-runes-01-what-are-runes"></a>什么是符文？（What are runes?）

> [!NOTE] **rune** <u>ruːn</u> *名词*
>
> 用作神秘或魔法符号的字母或标记。

符文（rune）是你在 `.svelte` 与 `.svelte.js`/`.svelte.ts` 文件中用来控制 Svelte 编译器的符号。如果把 Svelte 看作一门语言，符文就是语法的一部分——它们是*关键字*。

符文带有 `$` 前缀，看起来像函数：

```js
let message = $state('hello');
```

但它们与普通 JavaScript 函数有重要区别：

- 不需要导入——它们是语言的一部分
- 它们不是值——不能赋给变量，也不能作为参数传给函数
- 和 JavaScript 关键字一样，它们只在特定位置有效（放错位置时编译器会提示你）

> [!LEGACY]  
> 符文在 Svelte 5 之前并不存在。

## 核心要点总结

- 符文是控制 Svelte 编译器的语言级符号，带 `$` 前缀，形似函数。
- 符文是关键字而非值：无需导入、不可赋值或传参、只能在合法位置使用。
- 符文是 Svelte 5 引入的新概念。

---

# <a id="doc-02-runes-02-state"></a>$state（状态符文）

`$state` 符文让你创建*响应式状态*，即状态变化时 UI 会随之*响应*。

```svelte
<script>
	let count = $state(0);
</script>

<button onclick={() => count++}>
	clicks: {count}
</button>
```

与你可能接触过的其他框架不同，这里没有与状态交互的 API——`count` 就是一个数字，而不是对象或函数，你可以像更新其他变量一样更新它。


### 深度状态

如果 `$state` 用于数组或简单对象，结果是一个深度响应的*状态代理*。[代理（Proxy）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)让 Svelte 能在你读写属性时（包括通过 `array.push(...)` 这类方法）运行代码，从而触发细粒度更新。

状态会被递归代理，直到 Svelte 遇到数组或简单对象之外的东西（如类或用 `Object.create` 创建的对象）。例如这样的代码……

```js
let todos = $state([
	{
		done: false,
		text: 'add more todos'
	}
]);
```

……修改单个 todo 的属性会触发 UI 中依赖该特定属性的所有内容更新：

```js
let todos = [{ done: false, text: 'add more todos' }];
// ---cut---
todos[0].done = !todos[0].done;
```

如果向数组推入新对象，它也会被代理：

```js
let todos = [{ done: false, text: 'add more todos' }];
// ---cut---
todos.push({
	done: false,
	text: 'eat lunch'
});
```

> [!NOTE] 更新代理的属性时，原始对象*不会*被修改。如果需要在状态代理中使用自己的代理处理器，[应当先包装对象再包裹进 `$state`](https://svelte.dev/playground/hello-world?version=latest#H4sIAAAAAAAACpWR3WoDIRCFX2UqhWyIJL3erAulL9C7XnQLMe5ksbUqOpsfln33YuyGFNJC8UKdc2bOhw7Myk9kJXsJ0nttO9jcR5KEG9AWJDwHdzwxznbaYGTl68Do5JM_FRifuh-9X8Y9Gkq1rYx4q66cJbQUWcmqqIL2VDe2IYMEbvuOikBADi-GJDSkXG-phId0G-frye2DO2psQYDFQ0Ys8gQO350dUkEydEg82T0GOs0nsSG9g2IqgxACZueo2ZUlpdvoDC6N64qsg1QKY8T2bpZp8gpIfbCQ85Zn50Ud82HkeY83uDjspenxv3jXcSDyjPWf9L1vJf0GH666J-jLu1ery4dV257IWXBWGa0-xFDMQdTTn2ScxWKsn86ROsLwQxqrVR5QM84Ij8TKFD2-cUZSm4O2LSt30kQcvwCgCmfZnAIAAA==)。

注意，如果解构响应式值，得到的引用并不具备响应性——和普通 JavaScript 一样，它们在解构那一刻就被求值了：

```js
let todos = [{ done: false, text: 'add more todos' }];
// ---cut---
let { done, text } = todos[0];

// this will not affect the value of `done`
todos[0].done = !todos[0].done;
```


<a id="Classes"></a>
### 类

类实例不会被代理。你可以在类字段（无论是公有还是私有）中使用 `$state`，或者在构造函数中紧接在属性第一次赋值时使用：

```js
// @errors: 7006 2554
class Todo {
	done = $state(false);

	constructor(text) {
		this.text = $state(text);
	}

	reset() {
		this.text = '';
		this.done = false;
	}
}
```

> [!NOTE] 编译器会把 `done` 和 `text` 转换为类原型上引用私有字段的 `get`/`set` 方法。这意味着这些属性不可枚举。

在 JavaScript 中调用方法时，[`this`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) 的值很重要。下面这段无法工作，因为 `reset` 方法中的 `this` 会是 `<button>` 而不是 `Todo`：

```svelte
<button onclick={todo.reset}>
	reset
</button>
```

可以使用内联函数……

```svelte
<button onclick=+++{() => todo.reset()}>+++
	reset
</button>
```

……或者在类定义中使用箭头函数：

```js
// @errors: 7006 2554
class Todo {
	done = $state(false);

	constructor(text) {
		this.text = $state(text);
	}

	+++reset = () => {+++
		this.text = '';
		this.done = false;
	}
}
```

### 内置类

Svelte 提供了 `Set`、`Map`、`Date` 和 `URL` 等内置类的响应式实现，可从 [`svelte/reactivity`](svelte-reactivity) 导入。

## `$state.raw`

如果不想让对象和数组具备深度响应性，可以使用 `$state.raw`。

用 `$state.raw` 声明的状态不能被修改，只能被*重新赋值*。换句话说，不要给对象属性赋值或使用 `push` 之类的数组方法，而是直接替换整个对象或数组来更新：

```js
let person = $state.raw({
	name: 'Heraclitus',
	age: 49
});

// this will have no effect
person.age += 1;

// this will work, because we're creating a new person
person = {
	name: 'Heraclitus',
	age: 50
};
```

对于本来就不打算修改的大型数组和对象，这可以提升性能，因为省去了让它们具备响应性的开销。注意，原始状态可以*包含*响应式状态（例如由响应式对象组成的原始数组）。

和 `$state` 一样，可以用 `$state.raw` 声明类字段。

## `$state.snapshot`

要对深度响应的 `$state` 代理拍一个静态快照，使用 `$state.snapshot`：

```svelte
<script>
	let counter = $state({ count: 0 });

	function onclick() {
		// Will log `{ count: ... }` rather than `Proxy { ... }`
		console.log($state.snapshot(counter));
	}
</script>
```

当你需要把状态传给不期望代理的外部库或 API（如 `structuredClone`）时，这很有用。

如果某个值有 `toJSON` 方法，快照会克隆 `toJSON` 返回的值，而不是原始对象。

## `$state.eager`

当状态变化时，如果被 `await` 表达式使用，UI 可能不会立即反映出来，因为[更新是同步处理的](await-expressions#Synchronized-updates)。

某些情况下，你可能希望状态一变化就更新 UI。例如，用户点击链接时更新导航栏，让用户在等待新页面加载时获得视觉反馈。使用 `$state.eager(value)` 即可：

```svelte
<nav>
	<a href="/" aria-current={$state.eager(pathname) === '/' ? 'page' : null}>home</a>
	<a href="/about" aria-current={$state.eager(pathname) === '/about' ? 'page' : null}>about</a>
</nav>
```

请谨慎使用此特性，仅用于对用户操作提供即时反馈——一般而言，让 Svelte 协调更新会带来更好的用户体验。


## 把状态传入函数

JavaScript 是*按值传递*的语言——调用函数时，传入的是*值*而不是*变量*。换句话说：

```js
/// file: index.js
// @filename: index.js
// ---cut---
/**
 * @param {number} a
 * @param {number} b
 */
function add(a, b) {
	return a + b;
}

let a = 1;
let b = 2;
let total = add(a, b);
console.log(total); // 3

a = 3;
b = 4;
console.log(total); // still 3!
```

如果 `add` 想访问 `a` 和 `b` 的*当前*值，并返回当前的 `total`，就需要改用函数：

```js
/// file: index.js
// @filename: index.js
// ---cut---
/**
 * @param {() => number} getA
 * @param {() => number} getB
 */
function add(+++getA, getB+++) {
	return +++() => getA() + getB()+++;
}

let a = 1;
let b = 2;
let total = add+++(() => a, () => b)+++;
console.log(+++total()+++); // 3

a = 3;
b = 4;
console.log(+++total()+++); // 7
```

Svelte 的状态没有不同——当你引用用 `$state` 符文声明的内容时……

```js
let a = +++$state(1)+++;
let b = +++$state(2)+++;
```

……你访问的是它的*当前值*。

注意，"函数"是广义的——它涵盖代理的属性以及 [`get`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get)/[`set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/set) 属性……

```js
/// file: index.js
// @filename: index.js
// ---cut---
/**
 * @param {{ a: number, b: number }} input
 */
function add(input) {
	return {
		get value() {
			return input.a + input.b;
		}
	};
}

let input = $state({ a: 1, b: 2 });
let total = add(input);
console.log(total.value); // 3

input.a = 3;
input.b = 4;
console.log(total.value); // 7
```

……不过如果你发现自己写出这样的代码，可以考虑改用[类](#Classes)。


## 跨模块传递状态

你可以在 `.svelte.js` 和 `.svelte.ts` 文件中声明状态，但只有当状态没有被直接重新赋值时才能*导出*它。换句话说，不能这样做：

```js
/// file: state.svelte.js
export let count = $state(0);

export function increment() {
	count += 1;
}
```

这是因为对 `count` 的每次引用都会被 Svelte 编译器转换——上面的代码大致等价于：

```js
/// file: state.svelte.js (compiler output)
// @filename: index.ts
interface Signal<T> {
	value: T;
}

interface Svelte {
	state<T>(value?: T): Signal<T>;
	get<T>(source: Signal<T>): T;
	set<T>(source: Signal<T>, value: T): void;
}
declare const $: Svelte;
// ---cut---
export let count = $.state(0);

export function increment() {
	$.set(count, $.get(count) + 1);
}
```

> [!NOTE] 在[演练场](/playground)中点击 "JS Output" 选项卡，可以看到 Svelte 生成的代码。

由于编译器一次只处理一个文件，如果另一个文件导入了 `count`，Svelte 就不知道需要把每次引用包装进 `$.get` 和 `$.set`：

```js
// @filename: state.svelte.js
export let count = 0;

// @filename: index.js
// ---cut---
import { count } from './state.svelte.js';

console.log(typeof count); // 'object', not 'number'
```

这样，在模块间共享状态有两种选择——要么不重新赋值……

```js
// This is allowed — since we're updating
// `counter.count` rather than `counter`,
// Svelte doesn't wrap it in `$.state`
export const counter = $state({
	count: 0
});

export function increment() {
	counter.count += 1;
}
```

……要么不直接导出：

```js
let count = $state(0);

export function getCount() {
	return count;
}

export function increment() {
	count += 1;
}
```

## 核心要点总结

- `$state` 创建响应式状态，读写方式与普通变量一致，无需 `.value` 等包装。
- 数组与简单对象会递归成为深度状态代理，细粒度追踪属性读写；解构会失去响应性。
- 类实例不被代理，需在类字段或构造函数首次赋值处使用 `$state`。
- `$state.raw` 禁止原地修改、只能整体重新赋值，适合大型不可变数据；`$state.snapshot` 生成静态快照。
- `$state.eager` 让 `await` 场景下的 UI 立即获得反馈，应仅用于响应用户操作。
- 跨模块共享状态时，不能直接导出会被重新赋值的 `$state`；可导出不被重新赋值的对象，或用函数包装访问。

---

# <a id="doc-02-runes-03-derived"></a>$derived（派生符文）

派生状态用 `$derived` 符文声明：

```svelte
<script>
	let count = $state(0);
	let doubled = $derived(count * 2);
</script>

<button onclick={() => count++}>
	{doubled}
</button>

<p>{count} doubled is {doubled}</p>
```

`$derived(...)` 中的表达式应当没有副作用。Svelte 会禁止在派生表达式中修改状态（如 `count++`）。

和 `$state` 一样，可以把类字段标记为 `$derived`。

> [!NOTE] Svelte 组件中的代码只在创建时执行一次。如果没有 `$derived` 符文，即使 `count` 变化，`doubled` 也会保持初始值。

## `$derived.by`

有时需要创建复杂派生逻辑，无法塞进简短表达式。此时可以使用 `$derived.by`，它接受一个函数作为参数。

```svelte
<script>
	let numbers = $state([1, 2, 3]);
	let total = $derived.by(() => {
		let total = 0;
		for (const n of numbers) {
			total += n;
		}
		return total;
	});
</script>

<button onclick={() => numbers.push(numbers.length + 1)}>
	{numbers.join(' + ')} = {total}
</button>
```

本质上，`$derived(expression)` 等价于 `$derived.by(() => expression)`。

## 理解依赖

在 `$derived` 表达式（或 `$derived.by` 函数体）中同步读取的任何内容都被视为派生状态的*依赖*。状态变化时，派生值会被标记为*脏*，并在下次读取时重新计算。

此外，如果表达式包含 [`await`](await-expressions)，Svelte 会进行转换，使得 `await` *之后*读取的任何状态也被追踪——换句话说，在这样的代码中……

```js
let a = Promise.resolve(1);
let b = 2;
// ---cut---
let total = $derived(await a + b);
```

……`a` 和 `b` 都会被追踪，即使在初次执行之后，`b` 只有在 `a` 兑现后才会被读取。（这不适用于表达式所调用函数中的 `await`，只适用于表达式本身。）

若要把某状态排除在依赖之外，使用 [`untrack`](svelte#untrack)。

## 覆盖派生值

派生表达式会在依赖变化时重新计算，但你也可以通过重新赋值临时覆盖其值（除非用 `const` 声明）。这对*乐观 UI* 很有用：值派生自"真相来源"（如服务端数据），但你希望立即给用户反馈：

```svelte
<script>
	let { post, like } = $props();

	let likes = $derived(post.likes);

	async function onclick() {
		// increment the `likes` count immediately...
		likes += 1;

		// and tell the server, which will eventually update `post`
		try {
			await like();
		} catch {
			// failed! roll back the change
			likes -= 1;
		}
	}
</script>

<button {onclick}>🧡 {likes}</button>
```

> [!NOTE] 在 Svelte 5.25 之前，派生值是只读的。


## 派生值与响应性

与把对象和数组转换为[深度响应代理](\$state#Deep-state)的 `$state` 不同，`$derived` 的值保持原样。例如，在[这样的情况下](/playground/untitled#H4sIAAAAAAAAE4VU22rjMBD9lUHd3aaQi9PdstS1A3t5XvpQ2Ic4D7I1iUUV2UjjNMX431eS7TRdSosxgjMzZ45mjt0yzffIYibvy0ojFJWqDKCQVBk2ZVup0LJ43TJ6rn2aBxw-FP2o67k9oCKP5dziW3hRaUJNjoYltjCyplWmM1JIIAn3FlL4ZIkTTtYez6jtj4w8WwyXv9GiIXiQxLVs9pfTMR7EuoSLIuLFbX7Z4930bZo_nBrD1bs834tlfvsBz9_SyX6PZXu9XaL4gOWn4sXjeyzftv4ZWfyxubpzxzg6LfD4MrooxELEosKCUPigQCMPKCZh0OtQE1iSxcsmdHuBvCiHZXALLXiN08EL3RRkaJ_kDVGle0HcSD5TPEeVtj67O4Nrg9aiSNtBY5oODJkrL5QsHtN2cgXp6nSJMWzpWWGasdlsGEMbzi5jPr5KFr0Ep7pdeM2-TCelCddIhDxAobi1jqF3cMaC1RKp64bAW9iFAmXGIHfd4wNXDabtOLN53w8W53VvJoZLh7xk4Rr3CoL-UNoLhWHrT1JQGcM17u96oES5K-kc2XOzkzqGCKL5De79OUTyyrg1zgwXsrEx3ESfx4Bz0M5UjVMHB24mw9SuXtXFoN13fYKOM1tyUT3FbvbWmSWCZX2Er-41u5xPoml45svRahl9Wb9aasbINJixDZwcPTbyTLZSUsAvrg_cPuCR7s782_WU8343Y72Qtlb8OYatwuOQvuN13M_hJKNfxann1v1U_B1KZ_D_mzhzhz24fw85CSz2irtN9w9HshBK7AQAAA==)：

```js
// @errors: 7005
let items = $state([ /*...*/ ]);

let index = $state(0);
let selected = $derived(items[index]);
```

……你可以修改 `selected` 的属性（或 `bind:` 到它），这会影响底层 `items` 数组。如果 `items` *不是*深度响应的，修改 `selected` 就不会生效。

## 解构

如果对 `$derived` 声明使用解构，得到的变量都将具备响应性——这样……

```js
function stuff() { return { a: 1, b: 2, c: 3 } }
// ---cut---
let { a, b, c } = $derived(stuff());
```

……大致等价于：

```js
function stuff() { return { a: 1, b: 2, c: 3 } }
// ---cut---
let _stuff = $derived(stuff());
let a = $derived(_stuff.a);
let b = $derived(_stuff.b);
let c = $derived(_stuff.c);
```

## 更新传播

Svelte 使用一种叫*推拉式响应性*的机制——状态更新时，所有依赖它的内容（直接或间接）都会立即收到变更通知（"推"），但派生值直到真正被读取时才重新求值（"拉"）。

如果派生值的新值与旧值引用相同，下游更新会被跳过。换句话说，即使 `large` 依赖 `count`，Svelte 也只会在 `large` 变化时更新按钮文字，而不是在 `count` 变化时更新：

```svelte
<script>
	let count = $state(0);
	let large = $derived(count > 10);
</script>

<button onclick={() => count++}>
	{large}
</button>
```

## 核心要点总结

- `$derived` 声明派生状态，表达式必须无副作用；`$derived.by` 用于复杂派生逻辑。
- 同步读取的内容都是依赖；`await` 之后的状态也会被追踪，可用 `untrack` 排除。
- 派生值可临时重新赋值以实现乐观 UI，失败时回滚。
- 派生值不做深度代理，但底层深度响应式状态的属性修改仍可穿透。
- 解构派生值会得到多个响应式变量。
- Svelte 采用推拉式响应性，引用相同的新值会跳过下游更新。

---

# <a id="doc-02-runes-04-effect"></a> $effect（副作用符文）

副作用（effect）是在状态更新时运行的函数，可用于调用第三方库、在 `<canvas>` 元素上绘图或发起网络请求等场景。它们只在浏览器中运行，不会在服务端渲染期间执行。

一般而言，你*不*应该在副作用中更新状态，这会让代码变得复杂，并常常导致无休止的更新循环。如果你发现自己正在这么做，请参阅[何时不应使用 `$effect`](#When-not-to-use-$effect)了解替代方案。

可以用 `$effect` 符文创建副作用（[演示](/playground/untitled#H4sIAAAAAAAAE31S246bMBD9lZF3pSRSAqTVvrCAVPUP2sdSKY4ZwJJjkD0hSVH-vbINuWxXfQH5zMyZc2ZmZLVUaFn6a2R06ZGlHmBrpvnBvb71fWQHVOSwPbf4GS46TajJspRlVhjZU1HqkhQSWPkHIYdXS5xw-Zas3ueI6FRn7qHFS11_xSRZhIxbFtcDtw7SJb1iXaOg5XIFeQGjzyPRaevYNOGZIJ8qogbpe8CWiy_VzEpTXiQUcvPDkSVrSNZz1UlW1N5eLcqmpdXUvaQ4BmqlhZNUCgxuzFHDqUWNAxrYeUM76AzsnOsdiJbrBp_71lKpn3RRbii-4P3f-IMsRxS-wcDV_bL4PmSdBa2wl7pKnbp8DMgVvJm8ZNskKRkEM_OzyOKQFkgqOYBQ3Nq89Ns0nbIl81vMFN-jKoLMTOr-SOBOJS-Z8f5Y6D1wdcR8dFqvEBdetK-PHwj-z-cH8oHPY54wRJ8Ys7iSQ3Bg3VA9azQbmC9k35kKzYa6PoVtfwbbKVnBixBiGn7Pq0rqJoUtHiCZwAM3jdTPWCVtr_glhVrhecIa3vuksJ_b7TqFs4DPyriSjd5IwoNNQaAmNI-ESfR2p8zimzvN1swdCkvJHPH6-_oX8o1SgcIDAAA=)）：

```svelte
<script>
	let size = $state(50);
	let color = $state('#ff3e00');

	let canvas;

	$effect(() => {
		const context = canvas.getContext('2d');
		context.clearRect(0, 0, canvas.width, canvas.height);

		// this will re-run whenever `color` or `size` change
		context.fillStyle = color;
		context.fillRect(0, 0, size, size);
	});
</script>

<canvas bind:this={canvas} width="100" height="100"></canvas>
```

Svelte 运行副作用函数时，会追踪访问了哪些状态（和派生状态）（在 [`untrack`](svelte#untrack) 中访问的除外），并在这些状态后续变化时重新运行函数。

> [!NOTE] 如果你难以理解 `$effect` 为何重新运行或为何不运行，请参阅[理解依赖](#Understanding-dependencies)。如果你来自 Svelte 4，注意副作用的触发方式与你可能习惯的 `$:` 代码块不同。


### 理解生命周期

副作用会在组件挂载到 DOM 之后运行，并在状态变化后的[微任务](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide)中执行。重新运行会被批处理（即同时改变 `color` 和 `size` 不会导致两次独立运行），并且发生在所有 DOM 更新应用之后。

你可以在任何地方使用 `$effect`，不仅限于组件顶层，只要它是在父副作用运行期间被调用的即可。

> [!NOTE] Svelte 在内部使用副作用来表示模板中的逻辑和表达式——这就是 `<h1>hello {name}!</h1>` 在 `name` 变化时更新的原理。

副作用可以返回一个*清理函数*（teardown function），它会在副作用重新运行之前立即执行：

```svelte

<script>
	let count = $state(0);
	let milliseconds = $state(1000);

	$effect(() => {
		// This will be recreated whenever `milliseconds` changes
		const interval = setInterval(() => {
			count += 1;
		}, milliseconds);

		return () => {
			// if a teardown function is provided, it will run
			// a) immediately before the effect re-runs
			// b) when the component is destroyed
			clearInterval(interval);
		};
	});
</script>

<h1>{count}</h1>

<button onclick={() => (milliseconds *= 2)}>slower</button>
<button onclick={() => (milliseconds /= 2)}>faster</button>
```

清理函数运行时，*导致*副作用重新运行的状态变化会被临时还原，以保证副作用与清理函数中的值一致。如果无论如何都想看到最新值，使用 `$state.eager`：

```svelte

<script>
	let count = $state(1);

	$effect(() => {
		console.log('value in effect:', count);

		return () => {
			// changing `count` from 1 to 2 causes the effect
			// to re-run, but inside here `count` is still `1`
			console.log('value in teardown:', count);
			// to see the latest value, wrap it in $state.eager
			console.log('latest value:', $state.eager(count));
		};
	});
</script>

<button onclick={() => count += 1}>{count}</button>
```

副作用被销毁时也会运行清理函数，这发生在其父级被销毁时（例如组件被卸载）或父副作用重新运行时。


<a id="Understanding-dependencies"></a>
### 理解依赖

`$effect` 会自动捕获函数体中*同步*读取（包括通过函数调用间接读取）的任何响应式值（`$state`、`$derived`、`$props`），并将它们注册为依赖。当这些依赖变化时，`$effect` 会调度一次重新运行。

如果 `$state` 和 `$derived` 直接在 `$effect` 内部使用（例如在创建[响应式类](https://svelte.dev/docs/svelte/\$state#Classes)时），这些值*不会*被当作依赖。

*异步*读取的值——例如在 `await` 之后或 `setTimeout` 内部读取的——不会被追踪。这里，画布会在 `color` 变化时重绘，但不会在 `size` 变化时重绘（[演示](/playground/untitled#H4sIAAAAAAAAE31T246bMBD9lZF3pWSlBEirfaEQqdo_2PatVIpjBrDkGGQPJGnEv1e2IZfVal-wfHzmzJyZ4cIqqdCy9M-F0blDlnqArZjmB3f72XWRHVCRw_bc4me4aDWhJstSlllhZEfbQhekkMDKfwg5PFvihMvX5OXH_CJa1Zrb0-Kpqr5jkiwC48rieuDWQbqgZ6wqFLRcvkC-hYvnkWi1dWqa8ESQTxFRjfQWsOXiWzmr0sSLhEJu3p1YsoJkNUcdZUnN9dagrBu6FVRQHAM10sJRKgUG16bXcGxQ44AGdt7SDkTDdY02iqLHnJVU6hedlWuIp94JW6Tf8oBt_8GdTxlF0b4n0C35ZLBzXb3mmYn3ae6cOW74zj0YVzDNYXRHFt9mprNgHfZSl6mzml8CMoLvTV6wTZIUDEJv5us2iwMtiJRyAKG4tXnhl8O0yhbML0Wm-B7VNlSSSd31BG7z8oIZZ6dgIffAVY_5xdU9Qrz1Bnx8fCfwtZ7v8Qc9j3nB8PqgmMWlHIID6-bkVaPZwDySfWtKNGtquxQ23Qlsq2QJT0KIqb8dL0up6xQ2eIBkAg_c1FI_YqW0neLnFCqFpwmreedJYT7XX8FVOBfwWRhXstZrSXiwKQjUhOZeMIleb5JZfHWn2Yq5pWEpmR7Hv-N_wEqT8hEEAAA=)）：

```ts
// @filename: index.ts
declare let canvas: {
	width: number;
	height: number;
	getContext(type: '2d', options?: CanvasRenderingContext2DSettings): CanvasRenderingContext2D;
};
declare let color: string;
declare let size: number;

// ---cut---
$effect(() => {
	const context = canvas.getContext('2d');
	context.clearRect(0, 0, canvas.width, canvas.height);

	// this will re-run whenever `color` changes...
	context.fillStyle = color;

	setTimeout(() => {
		// ...but not when `size` changes
		context.fillRect(0, 0, size, size);
	}, 0);
});
```

副作用只在其读取的*对象*发生变化时重新运行，而不会在对象内部属性变化时重新运行。（如果想在开发时观察对象*内部*的变化，可以用 [`$inspect`](\$inspect)。）

```svelte
<script>
	let state = $state({ value: 0 });
	let derived = $derived({ value: state.value * 2 });

	// this will run once, because `state` is never reassigned (only mutated)
	$effect(() => {
		state;
	});

	// this will run whenever `state.value` changes...
	$effect(() => {
		state.value;
	});

	// ...and so will this, because `derived` is a new object each time
	$effect(() => {
		derived;
	});
</script>

<button onclick={() => (state.value += 1)}>
	{state.value}
</button>

<p>{state.value} doubled is {derived.value}</p>
```

副作用只依赖它上一次运行时读取的值。这对包含条件代码的副作用有有趣的含义。

例如，如果下面的代码片段中 `condition` 为 `true`，`if` 块中的代码会运行，`color` 会被求值。这意味着修改 `condition` 或 `color` [都会导致副作用重新运行](/playground/untitled#H4sIAAAAAAAAE21RQW6DMBD8ytaNBJHaJFLViwNIVZ8RcnBgXVk1xsILTYT4e20TQg89IOPZ2fHM7siMaJBx9tmaWpFqjQNlAKXEihx7YVJpdIyfRkY3G4gB8Pi97cPanRtQU8AuwuF_eNUaQuPlOMtc1SlLRWlKUo1tOwJflUikQHZtA0klzCDc64Imx0ANn8bInV1CDhtHgjClrsftcSXotluLybOUb3g4JJHhOZs5WZpuIS9gjNqkJKQP5e2ClrR4SMdZ13E4xZ8zTPOTJU2A2uE_PQ9COCI926_hTVarIU4hu_REPlBrKq2q73ycrf1N-vS4TMUsulaVg3EtR8H9rFgsg8uUsT1B2F9eshigZHBRpuaD0D3mY8Qm2BfB5N2YyRzdNEYVDy0Ja-WsFjcOUuP1HvFLWA6H3XuHTUSmmDV2--0TXonxsKbp7G9C6R__NONS-MFNvxj_d6mBAgAA)。

反之，如果 `condition` 为 `false`，`color` 不会被求值，副作用*只*会在 `condition` 变化时重新运行。

```ts
// @filename: ambient.d.ts
declare module 'canvas-confetti' {
	interface ConfettiOptions {
		colors: string[];
	}

	function confetti(opts?: ConfettiOptions): void;
	export default confetti;
}

// @filename: index.js
// ---cut---
import confetti from 'canvas-confetti';

let condition = $state(true);
let color = $state('#ff3e00');

$effect(() => {
	if (condition) {
		confetti({ colors: [color] });
	} else {
		confetti();
	}
});
```


## `$effect.pre`

在极少数情况下，你可能需要在 DOM 更新*之前*运行代码。为此可以使用 `$effect.pre` 符文：

```svelte
<script>
	import { tick } from 'svelte';

	let div = $state();
	let messages = $state([]);

	// ...

	$effect.pre(() => {
		if (!div) return; // not yet mounted

		// reference `messages` array length so that this code re-runs whenever it changes
		messages.length;

		// autoscroll when new messages are added
		if (div.offsetHeight + div.scrollTop > div.scrollHeight - 20) {
			tick().then(() => {
				div.scrollTo(0, div.scrollHeight);
			});
		}
	});
</script>

<div bind:this={div}>
	{#each messages as message}
		<p>{message}</p>
	{/each}
</div>
```

`$effect.pre` 在它之后被调度的 DOM 更新之前运行，而不是在刷新中的每一次 DOM 变动之前——父组件的 DOM 可能已经更新。使用 [await 表达式](await-expressions)时，同一组件中的 `{#if ...}` 和 `{#each ...}` 等块级更新也会在 `$effect.pre` 之前运行。

除时机不同外，`$effect.pre` 的工作方式与 `$effect` 完全一致。

## `$effect.tracking`

`$effect.tracking` 符文是一项高级特性，它告诉你代码是否运行在追踪上下文中，例如副作用内部或模板内部：

```svelte

<script>
	console.log('in component setup:', $effect.tracking()); // false

	$effect(() => {
		console.log('in effect:', $effect.tracking()); // true
	});
</script>

<p>in template: {$effect.tracking()}</p> 
```

它用于实现类似 [`createSubscriber`](/docs/svelte/svelte-reactivity#createSubscriber) 的抽象：只有当响应式值被追踪时（而不是例如在事件处理器中读取时）才创建监听器来更新这些值。

## `$effect.pending`

在组件中使用 [`await`](await-expressions) 时，`$effect.pending()` 符文告诉你当前[边界](svelte-boundary)中有多少个待定的 Promise，不包括子边界：

```svelte

<script>
	let a = $state(1);
	let b = $state(2);

	async function add(a, b) {
		await new Promise((f) => setTimeout(f, 500)); // artificial delay
		return a + b;
	}
</script>

<button onclick={() => a++}>a++</button>
<button onclick={() => b++}>b++</button>

<p>{a} + {b} = {await add(a, b)}</p>

{#if $effect.pending()}
	<p>pending promises: {$effect.pending()}</p>
{/if}
```

## `$effect.root`

`$effect.root` 符文是一项高级特性，它创建一个不被追踪、也不会自动清理的作用域。这对需要手动控制的嵌套副作用很有用。该符文还允许在组件初始化阶段之外创建副作用。

```js
const destroy = $effect.root(() => {
	$effect(() => {
		// setup
	});

	return () => {
		// cleanup
	};
});

// later...
destroy();
```


<a id="When-not-to-use-$effect"></a>
## 何时不应使用 `$effect`

一般来说，`$effect` 最好被看作一个逃生舱——适用于分析统计和直接 DOM 操作等场景——而不是应该频繁使用的工具。尤其要避免用它来同步状态。不要这样写……

```svelte
<script>
	let count = $state(0);
	let doubled = $state();

	// don't do this!
	$effect(() => {
		doubled = count * 2;
	});
</script>
```

……而要这样写：

```svelte
<script>
	let count = $state(0);
	let doubled = $derived(count * 2);
</script>
```

> [!NOTE] 对于比 `count * 2` 这类简单表达式更复杂的场景，也可以使用 `$derived.by`。

如果你使用副作用是因为想重新赋值派生值（例如构建乐观 UI），请注意从 Svelte 5.25 起，[派生值可以被直接覆盖](\$derived#Overriding-derived-values)。

你可能会想用副作用把两个值关联起来，写出很绕的代码。下面的例子展示了相互关联的"已花费金额"和"剩余金额"两个输入框。更新其中一个，另一个也应相应更新。不要为此使用副作用……

```svelte

<script>
	const total = 100;
	let spent = $state(0);
	let left = $state(total);

	$effect(() => {
		left = total - spent;
	});

	$effect(() => {
		spent = total - left;
	});
</script>

<label>
	<input type="range" bind:value={spent} max={total} />
	{spent}/{total} spent
</label>

<label>
	<input type="range" bind:value={left} max={total} />
	{left}/{total} left
</label>

<style>
	label {
		display: flex;
		gap: 0.5em;
	}
</style>
```

……而应使用 `oninput` 回调，或者更好的做法是尽可能使用[函数绑定](bind#Function-bindings)：

```svelte

<script>
	const total = 100;
	let spent = $state(0);
	let left = $derived(total - spent);

+++	function updateLeft(left) {
		spent = total - left;
	}+++
</script>

<label>
	<input type="range" bind:value={spent} max={total} />
	{spent}/{total} spent
</label>

<label>
	<input type="range" +++bind:value={() => left, updateLeft}+++ max={total} />
	{left}/{total} left
</label>

<style>
	label {
		display: flex;
		gap: 0.5em;
	}
</style>
```

如果你确实必须在副作用中更新 `$state`，并且因为读写同一个 `$state` 而遇到无限循环，请使用 [untrack](svelte#untrack)。

## 核心要点总结

- 副作用在状态更新后运行，仅在浏览器执行；适合第三方库、Canvas 绘图、网络请求等操作。
- 副作用在挂载后、DOM 更新后的微任务中运行，重新运行会被批处理；可返回清理函数。
- 只追踪同步读取的响应式值；异步读取不被追踪；依赖是"上次运行时读取的值"。
- `$effect.pre` 在 DOM 更新前运行；`$effect.tracking` 判断是否处于追踪上下文；`$effect.pending` 查询待定 Promise 数；`$effect.root` 创建手动管理的作用域。
- 不要用副作用同步状态，应使用 `$derived` / `$derived.by` 或函数绑定；必要时可用 `untrack` 避免循环。

---

# <a id="doc-02-runes-05-props"></a>$props（属性符文）

组件的输入称为*属性*（props），是 *properties* 的缩写。向组件传递属性就像向元素传递特性一样：

```svelte

<script>
	import MyComponent from './MyComponent.svelte';
</script>

<MyComponent adjective="cool" />
```

在另一侧的 `MyComponent.svelte` 中，可以用 `$props` 符文接收属性……

```svelte

<script>
	let props = $props();
</script>

<p>this component is {props.adjective}</p>
```

……不过更常见的做法是[*解构*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)属性：

```svelte

<script>
	let +++{ adjective }+++ = $props();
</script>

<p>this component is {+++adjective+++}</p>
```

## 回退值

解构允许声明回退值，当父组件没有设置某个属性（或值为 `undefined`）时使用：

```js
let { adjective = 'happy' } = $props();
```

> [!NOTE] 回退值不会变成响应式状态代理（更多信息见[更新属性](#Updating-props)）

## 重命名属性

还可以用解构赋值重命名属性，当属性名不是合法标识符，或是像 `super` 这样的 JavaScript 关键字时，这是必需的：

```js
let { super: trouper = 'lights are gonna find me' } = $props();
```

## 其余属性

最后，可以用*剩余属性*（rest property）获取其余的属性：

```js
let { a, b, c, ...others } = $props();
```


<a id="Updating-props"></a>
## 更新属性

组件中属性的引用会随属性本身更新——`App.svelte` 中的 `count` 变化时，`Child.svelte` 中的也会变化。但子组件可以临时覆盖属性值，这对未保存的临时状态很有用：

```svelte

<script>
	import Child from './Child.svelte';

	let count = $state(0);
</script>

<button onclick={() => (count += 1)}>
	clicks (parent): {count}
</button>

<Child {count} />
```

```svelte

<script>
	let { count } = $props();
</script>

<button onclick={() => (count += 1)}>
	clicks (child): {count}
</button>
```

虽然可以临时*重新赋值*属性，但除非属性是[可绑定的](\$bindable)，否则不应*修改*（mutate）它。

如果属性是普通对象，修改不会生效：

```svelte

<script>
	import Child from './Child.svelte';
</script>

<Child object={{ count: 0 }} />
```

```svelte

<script>
	let { object } = $props();
</script>

<button onclick={() => {
	// has no effect
	object.count += 1
}}>
	clicks: {object.count}
</button>
```

但如果属性是响应式状态代理，修改*会*生效，不过你会看到 [`ownership_invalid_mutation`](runtime-warnings#Client-warnings-ownership_invalid_mutation) 警告，因为该组件正在修改不"属于"它的状态：

```svelte

<script>
	import Child from './Child.svelte';

	let object = $state({count: 0});
</script>

<Child {object} />
```

```svelte

<script>
	let { object } = $props();
</script>

<button onclick={() => {
	// will cause the count below to update,
	// but with a warning. Don't mutate
	// objects you don't own!
	object.count += 1
}}>
	clicks: {object.count}
</button>
```

未用 `$bindable` 声明的属性，其回退值保持原样——不会转为响应式状态代理——因此修改不会触发更新：

```svelte

<script>
	import Child from './Child.svelte';
</script>

<Child />
```

```svelte

<script>
	let { object = { count: 0 } } = $props();
</script>

<button onclick={() => {
	// has no effect if the fallback value is used
	object.count += 1
}}>
	clicks: {object.count}
</button>
```

总结：不要修改属性。要么用回调属性传递变更，要么（如果父子组件需要共享同一对象）使用 [`$bindable`](\$bindable) 符文。

## 类型安全

可以像标注其他变量声明一样标注属性，为组件添加类型安全。在 TypeScript 中看起来像这样……

```svelte
<script lang="ts">
	let { adjective }: { adjective: string } = $props();
</script>
```

……而在 JSDoc 中可以这样：

```svelte
<script>
	/** @type {{ adjective: string }} */
	let { adjective } = $props();
</script>
```

当然，也可以把类型声明与标注分开：

```svelte
<script lang="ts">
	interface Props {
		adjective: string;
	}

	let { adjective }: Props = $props();
</script>
```

> [!NOTE] 原生 DOM 元素的接口由 `svelte/elements` 模块提供（见[为包装组件标注类型](typescript#Typing-wrapper-components)）

如果组件暴露了如 `children` 这样的[代码片段](snippet)属性，应使用从 `'svelte'` 导入的 `Snippet` 接口标注类型——示例见[为代码片段标注类型](snippet#Typing-snippets)。

推荐添加类型，它能让使用你组件的人轻松发现应该提供哪些属性。

## `$props.id()`

该符文在 5.20.0 版本中加入，生成对当前组件实例唯一的 ID。水合服务端渲染的组件时，该值在服务端和客户端保持一致。

这对通过 `for` 和 `aria-labelledby` 等属性关联元素很有用。

```svelte
<script>
	const uid = $props.id();
</script>

<form>
	<label for="{uid}-firstname">First Name: </label>
	<input id="{uid}-firstname" type="text" />

	<label for="{uid}-lastname">Last Name: </label>
	<input id="{uid}-lastname" type="text" />
</form>
```

## 核心要点总结

- 属性（props）是组件输入，用 `$props()` 接收，通常配合解构使用。
- 解构可声明回退值、重命名属性（如关键字 `super`）以及用剩余属性收集其余属性。
- 子组件可临时重新赋值属性，但不要修改（mutate）属性；修改状态代理会触发所有权警告。
- 推荐为属性标注类型（TypeScript 或 JSDoc）；代码片段属性用 `Snippet` 接口。
- `$props.id()` 生成组件实例唯一 ID，服务端渲染水合时保持一致，适合关联表单标签。

---

# <a id="doc-02-runes-06-bindable"></a> $bindable（可绑定属性符文）

通常情况下，属性是单向的，从父组件流向子组件。这让你容易理解应用中的数据流向。

在 Svelte 中，组件属性可以被*绑定*，这意味着数据也可以从子组件*向上*流向父组件。这不是你应该经常做的事——过度使用会让数据流变得不可预测、组件难以维护——但如果谨慎且节制地使用，它可以简化代码。

这也意味着状态代理可以在子组件中被*修改*（mutate）。

> [!NOTE] 普通属性也可以被修改，但强烈不建议这样做——Svelte 检测到组件修改不"属于"它的状态时会发出警告。

要把属性标记为可绑定，使用 `$bindable` 符文：

```svelte
/// file: FancyInput.svelte
<script>
	let { value = $bindable(), ...props } = $props();
</script>

<input bind:value={value} {...props} />

<style>
	input {
		font-family: 'Comic Sans MS';
		color: deeppink;
	}
</style>
```

现在，使用 `<FancyInput>` 的组件可以添加 [`bind:`](bind) 指令（[演示](/playground/untitled#H4sIAAAAAAAAE3WQwWrDMBBEf2URBSfg2nfFMZRCoYeecqx6UJx1IyqvhLUONcb_XqSkTUOSk1az7DBvJtEai0HI90nw6FHIJIhckO7i78n7IhzQctS2OuAtvXHESByEFFVoeuO5VqTYdN71DC-amvGV_MDQ9q6DrCjP0skkWymKJxYZOgxBfyKs4SGwZlxke7TWZcuVoqo8-1P1z3lraCcP2g64nk4GM5S1osrXf0JV-lrkgvGbheR-wDm_g30V8JL-1vpOCZFogpQsEsWcemtxscyhKArfOx9gjps0Lq4hzRVfemaYfu-PoIqqwKPFY_XpaIqj4tYRP7a6M3aUkD27zjSw0RTgbZN6Z8WNs66XsEP03tBXUueUJFlelvYx_wCuI3leNwIAAA==)）：

```svelte
/// file: App.svelte
<script>
	import FancyInput from './FancyInput.svelte';

	let message = $state('hello');
</script>

<FancyInput bind:value={message} />
<p>{message}</p>
```

父组件并不*必须*使用 `bind:`——它也可以只传一个普通属性。有些父组件并不想听子组件说什么。

此时，可以为完全没传属性的情况指定回退值：

```js
/// file: FancyInput.svelte
let { value = $bindable('fallback'), ...props } = $props();
```

当可绑定属性有回退值时，若父组件使用 `bind:`，必须传入非 `undefined` 的值。这避免了该用哪个值的歧义，因为绑定要求父子组件共享同一个值。

## 核心要点总结

- 属性默认单向（父→子）；`$bindable` 让属性可双向绑定，数据可从子流向父。
- 可绑定属性允许子组件修改状态代理，但普通属性的修改会触发所有权警告。
- 父组件可选择不使用 `bind:`，此时可为可绑定属性指定回退值。
- 有回退值时，`bind:` 必须传非 `undefined` 的值，以避免绑定值歧义。

---

# <a id="doc-02-runes-07-inspect"></a>$inspect（检查符文）

> [!NOTE] `$inspect` 只在开发环境中有效。在生产构建中它会变成空操作（noop）。

`$inspect` 符文大致等同于 `console.log`，区别在于参数变化时它会重新运行。`$inspect` 会深度追踪响应式状态，这意味着通过细粒度响应性更新对象或数组内部的内容也会触发它重新执行：

```svelte

<script>
	let count = $state(0);
	let message = $state('hello');

	$inspect(count, message); // will console.log when `count` or `message` change
</script>

<button onclick={() => count++}>Increment</button>
<input bind:value={message} />
```

更新时会打印堆栈跟踪，方便定位状态变化的来源（但在演练场中由于技术限制无法做到）。

## $inspect(...).with

`$inspect(...)` 返回一个带有 `with` 方法的对象，可以传入一个回调来替代 `console.log`。回调的第一个参数是 `"init"` 或 `"update"`；后续参数是传给 `$inspect` 的值：

```svelte

<script>
	let count = $state(0);

	$inspect(count).with((type, count) => {
		if (type === 'update') {
			debugger; // or `console.trace`, or whatever you want
		}
	});
</script>

<button onclick={() => count++}>Increment</button>
```

## $inspect.trace(...)

该符文在 5.14 版本中加入，使 surrounding 函数在开发环境被*追踪*。每当该函数作为[副作用](\$effect)或[派生](\$derived)的一部分重新运行时，控制台会打印出是哪部分响应式状态导致副作用触发的信息。

```svelte
<script>
	import { doSomeWork } from './elsewhere';

	$effect(() => {
		+++// $inspect.trace must be the first statement of a function body+++
		+++$inspect.trace();+++
		doSomeWork();
	});
</script>
```

`$inspect.trace` 接受一个可选的第一个参数作为标签。

## 在模板中

你也可以在独立的模板表达式中使用 `$inspect(...)`。这对检查只在块内可用的值很有用：

```svelte

<script>
	let users = $state([{ firstname: 'Ada', lastname: 'Lovelace' }]);
</script>

{#each users as user}
	{$inspect(user)}
	<h1>Hello {user.firstname}!</h1>
{/each}
```

## 核心要点总结

- `$inspect` 类似 `console.log`，但参数变化会重新运行，且深度追踪状态变化，仅开发环境有效。
- 更新时会打印堆栈跟踪以定位状态变化来源（演练场例外）。
- `.with(callback)` 可自定义输出，回调首个参数为 `"init"` 或 `"update"`。
- `$inspect.trace()`（5.14+）追踪函数重跑的原因，必须是函数体首条语句，可指定标签。
- 可在模板表达式中直接使用 `$inspect(...)` 检查块内局部值。

---

# <a id="doc-02-runes-08-host"></a> $host（宿主符文）

把组件编译为[自定义元素](custom-elements)时，`$host` 符文提供对宿主元素的访问，让你可以（例如）派发自定义事件（[演示](/playground/untitled#H4sIAAAAAAAAE41Ry2rDMBD8FSECtqkTt1fHFpSSL-ix7sFRNkTEXglrnTYY_3uRlDgxTaEHIfYxs7szA9-rBizPPwZOZwM89wmecqxbF70as7InaMjltrWFR3mpkQDJ8pwXVnbKkKiwItUa3RGLVtk7gTHQXRDR2lXda4CY1D0SK9nCUk0QPyfrCovsRoNFe17aQOAwGncgO2gBqRzihJXiQrEs2csYOhQ-7HgKHaLIbpRhhBG-I2eD_8ciM4KnnOCbeE5dD2P6h0Dz0-Yi_arNhPLJXBtSGi2TvSXdbpqwdsXvjuYsC1veabvvUTog2ylrapKH2G2XsMFLS4uDthQnq2t1cwKkGOGLvYU5PvaQxLsxOkPmsm97Io1Mo2yUPF6VnOZFkw1RMoopKLKAE_9gmGxyDFMwMcwN-Bx_ABXQWmOtAgAA))：

```svelte
/// file: Stepper.svelte
<svelte:options customElement="my-stepper" />

<script>
	function dispatch(type) {
		+++$host()+++.dispatchEvent(new CustomEvent(type));
	}
</script>

<button onclick={() => dispatch('decrement')}>decrement</button>
<button onclick={() => dispatch('increment')}>increment</button>
```

```svelte
/// file: App.svelte
<script>
	import './Stepper.svelte';

	let count = $state(0);
</script>

<my-stepper
	ondecrement={() => count -= 1}
	onincrement={() => count += 1}
></my-stepper>

<p>count: {count}</p>
```

## 核心要点总结

- `$host` 仅在组件编译为自定义元素时可用，返回宿主元素。
- 典型用途是通过 `$host().dispatchEvent(...)` 从组件内部派发自定义事件。
- 宿主自定义元素可通过 `on<event>` 属性监听这些事件，与普通 DOM 事件一致。

---

# <a id="doc-02-runes-index"></a>符文（Runes）

本部分介绍 Svelte 5 的符文（rune）：控制编译器行为的语言级关键字。

## 核心要点总结

- 什么是符文：符文是控制编译器的语言关键字，带 `$` 前缀。
- `$state`：创建响应式状态，支持深度代理、原始状态与快照。
- `$derived`：声明派生状态，支持复杂派生与依赖追踪。
- `$effect`：声明副作用，支持依赖追踪与清理。
- `$props` / `$bindable`：声明组件属性与可绑定属性。
- `$inspect` / `$host`：调试状态与访问自定义元素宿主。

---

# <a id="doc-03-template-syntax-01-basic-markup"></a>基础标记（Basic markup）

Svelte 组件中的标记可以看作 HTML++。

## 标签

小写标签（如 `<div>`）表示普通 HTML 元素。大写标签或使用点记法的标签（如 `<Widget>` 或 `<my.stuff>`）表示*组件*。

```svelte
<script>
	import Widget from './Widget.svelte';
</script>

<div>
	<Widget />
</div>
```


## 元素属性

默认情况下，属性的行为与其 HTML 对应项完全一致。

```svelte
<div class="foo">
	<button disabled>can't touch this</button>
</div>
```

和 HTML 一样，值可以不加引号。

```svelte
<input type=checkbox />
```

属性值可以包含 JavaScript 表达式。

```svelte
<a href="page/{p}">page {p}</a>
```

也可以*本身*就是 JavaScript 表达式。

```svelte
<button disabled={!clickable}>...</button>
```

布尔属性在值为[真值](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)时会添加到元素上，为[假值](https://developer.mozilla.org/en-US/docs/Glossary/Falsy)时则被排除。

所有其他属性都会被包含，除非其值为[空值](https://developer.mozilla.org/en-US/docs/Glossary/Nullish)（`null` 或 `undefined`）。

```svelte
<input required={false} placeholder="This input field is not required" />
<div title={null}>This div has no title attribute</div>
```

> [!NOTE] 给单个表达式加引号不会影响值的解析方式，但在 Svelte 6 中会导致值被强制转换为字符串：
>
> ```svelte
> <button disabled="{number !== 42}">...</button>
> ```

当属性名和值相同（`name={name}`）时，可以替换为 `{name}`。

```svelte
<button {disabled}>...</button>

```

表单元素（`<input>`、`<textarea>`，以及自 5.57.0 起的 `<select>`）接受 `defaultValue` 和 `defaultChecked`（用于复选框和单选按钮）属性——它们决定表单[重置](/playground/untitled#H4sIAAAAAAAAE22PwWrDMAyGXyX8Z7PcQxIoe4Medpl3cByFhTlysOStofTdi9sEethJ4pf08ekKdguhwUiTy0E_XMhUOR6rPXj_Jv9DIwymOZCg-bxCt7WclADmAJzW9U1-KWjJBif0X-4jK7EKGrRTTEtv2Wo785q1KvudRRZKpbU4FB5OnYXjyNsSs1hU9etl8eksfFEd4sXiYEkexKd5eIHt_xyAIatGPgiJhNSiP5fa1s9hb7mtH7IwULooGk2Zbl8G6ubwN_OIZnJByMDJxv45N_BZNC5n4pESpX3ndgeZS_rqcgEAAA)时的行为。

## 组件属性

按照约定，传递给组件的值称为*属性*（properties 或 props），而不是*特性*（attributes）——后者是 DOM 的概念。

和元素一样，`name={name}` 可以替换为 `{name}` 简写。

```svelte
<Widget foo={bar} answer={42} text="hello" />
```

## 展开属性

*展开属性*允许一次向元素或组件传递多个属性。

元素或组件可以有多个展开属性，并与普通属性交错。顺序很重要——如果 `things.a` 存在，它会优先于 `a="b"`，而 `c="d"` 会优先于 `things.c`：

```svelte
<Widget a="b" {...things} c="d" />
```

## 事件

通过给元素添加以 `on` 开头的属性，可以监听 DOM 事件。例如，要监听 `click` 事件，给按钮添加 `onclick` 属性：

```svelte
<button onclick={() => console.log('clicked')}>click me</button>
```

事件属性区分大小写。`onclick` 监听 `click` 事件，`onClick` 监听 `Click` 事件，两者不同。这确保你能监听名称中含大写字符的自定义事件。

因为事件就是属性，所以适用与属性相同的规则：

- 可以使用简写形式：`<button {onclick}>click me</button>`
- 可以展开：`<button {...thisSpreadContainsEventAttributes}>click me</button>`

在时机上，事件属性总是在绑定事件（如 `bind:value` 的更新）之后触发。底层有些事件处理器直接用 `addEventListener` 附加，另一些则是*委托*的。

使用 `ontouchstart` 和 `ontouchmove` 事件属性时，处理器是[被动的](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#using_passive_listeners)以提升性能。这让浏览器可以立即滚动文档，而不必等待确认事件处理器是否调用 `event.preventDefault()`，从而显著改善响应性。

在极少数需要阻止这些事件默认行为的情况下，应改用 [`on`](svelte-events#on)（例如在[附加](@attach)内部）。

### 事件委托

为减少内存占用并提升性能，Svelte 使用一种称为事件委托的技术。对于某些事件（见下方列表），应用根节点上的单个事件监听器负责运行事件路径上的所有处理器。

需要注意几点：

- 手动派发带有委托监听器的事件时，务必设置 `{ bubbles: true }` 选项，否则事件无法到达应用根节点
- 直接使用 `addEventListener` 时，避免调用 `stopPropagation`，否则事件无法到达应用根节点、处理器不会被调用。类似地，在应用根节点内手动添加的处理器会在捕获和冒泡阶段都*先于*更深 DOM 中以声明方式添加的处理器（如 `onclick={...}`）运行。基于这些原因，最好使用从 `svelte/events` 导入的 `on` 函数而非 `addEventListener`，它能确保顺序正确并妥善处理 `stopPropagation`。

以下事件处理器会被委托：

- `beforeinput`
- `click`
- `change`
- `dblclick`
- `contextmenu`
- `focusin`
- `focusout`
- `input`
- `keydown`
- `keyup`
- `mousedown`
- `mousemove`
- `mouseout`
- `mouseover`
- `mouseup`
- `pointerdown`
- `pointermove`
- `pointerout`
- `pointerover`
- `pointerup`
- `touchend`
- `touchmove`
- `touchstart`


## 文本表达式

JavaScript 表达式可以用花括号包裹作为文本插入。

```svelte
{expression}
```

值为 `null` 或 `undefined` 的表达式会被省略；其他值会被[强制转换为字符串](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String#string_coercion)。

在 Svelte 模板中可以通过[HTML 实体](https://developer.mozilla.org/docs/Glossary/Entity)字符串包含花括号：`{` 用 `&lbrace;`、`&lcub;` 或 `&#123;`，`}` 用 `&rbrace;`、`&rcub;` 或 `&#125;`。

如果使用正则（`RegExp`）[字面量记法](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp#literal_notation_and_constructor)，需要用括号包裹。

```svelte
<h1>Hello {name}!</h1>
<p>{a} + {b} = {a + b}.</p>

<div>{(/^[A-Za-z ]+$/).test(value) ? x : y}</div>
```

表达式会被字符串化并转义，以防止代码注入。如果要渲染 HTML，改用 `{@html}` 标签。

```svelte
{@html potentiallyUnsafeHtmlString}
```

> [!NOTE] 务必对传入的字符串进行转义，或只填入你可控的值，以防止 [XSS 攻击](https://owasp.org/www-community/attacks/xss/)

## 注释

可以在组件中使用 HTML 注释。

```svelte
<h1>Hello world</h1>
```

以 `svelte-ignore` 开头的注释会禁用下一段标记的警告。通常这些是无障碍访问警告；请确保禁用它们有正当理由。

```svelte

<input bind:value={name} autofocus />
```

可以添加以 `@component` 开头的特殊注释，它会在其他文件中悬停组件名时显示。

```svelte

<script>
	let { name } = $props();
</script>

<main>
	<h1>
		Hello, {name}
	</h1>
</main>
```

也可以在标签内属性之间放置 JavaScript 风格的注释：

```svelte
<div
  // this is a comment!
  data-foo="bar"
>
  foo bar
</div>
```

## 核心要点总结

- 小写标签是 HTML 元素，大写或点记法标签是组件。
- 属性支持表达式、简写、布尔/空值语义与展开语法；顺序决定优先级。
- 事件用 `on` 前缀属性监听，区分大小写，可用简写与展开；部分事件由根节点委托处理。
- 文本表达式用花括号，null/undefined 被省略，其余转为字符串并转义。
- 支持 HTML 注释、`svelte-ignore` 警告抑制和 `@component` 文档注释。

---

# <a id="doc-03-template-syntax-02-if"></a>{#if ...}（条件块）

```svelte

{#if expression}...{/if}
```

```svelte

{#if expression}...{:else if expression}...{/if}
```

```svelte

{#if expression}...{:else}...{/if}
```

需要条件渲染的内容可以包裹在 if 块中。

```svelte
{#if answer === 42}
	<p>what was the question?</p>
{/if}
```

可以用 `{:else if expression}` 添加更多条件，并可选择以 `{:else}` 子句结尾。

```svelte
{#if porridge.temperature > 100}
	<p>too hot!</p>
{:else if 80 > porridge.temperature}
	<p>too cold!</p>
{:else}
	<p>just right!</p>
{/if}
```

（块不必包裹元素，也可以包裹元素内的文本。）

## 核心要点总结

- `{#if expression}` 实现条件渲染，支持 `{:else if}` 与 `{:else}` 分支。
- 块可包裹元素或纯文本。

---

# <a id="doc-03-template-syntax-03-each"></a>{#each ...}（循环块）

```svelte

{#each expression as name}...{/each}
```

```svelte

{#each expression as name, index}...{/each}
```

可以用 each 块遍历值。这些值可以是数组、类数组对象（即任何有 `length` 属性的对象），或 `Map`、`Set` 这类可迭代对象。（内部会用 [`Array.from`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from) 把它们转换为数组。）

如果值为 `null` 或 `undefined`，会被当作空数组处理（在适用情况下会渲染 [else 块](#Else-blocks)）。

```svelte
<h1>Shopping list</h1>
<ul>
	{#each items as item}
		<li>{item.name} x {item.qty}</li>
	{/each}
</ul>
```

each 块还可以指定_索引\_，等同于 `array.map(...)` 回调的第二个参数：

```svelte
{#each items as item, i}
	<li>{i + 1}: {item.name} x {item.qty}</li>
{/each}
```


## 带键的 each 块

```svelte

{#each expression as name (key)}...{/each}
```

```svelte

{#each expression as name, index (key)}...{/each}
```

如果提供了_键_表达式（它必须能唯一标识每个列表项），Svelte 会在数据变化时用它智能更新列表：插入、移动和删除项，而不是在末尾增删项并更新中间的状态。

键可以是任意对象，但推荐使用字符串和数字，因为它们能在对象本身变化时保持身份不变。

```svelte
{#each items as item (item.id)}
	<li>{item.name} x {item.qty}</li>
{/each}


{#each items as item, i (item.id)}
	<li>{i + 1}: {item.name} x {item.qty}</li>
{/each}
```

在 each 块中可以自由使用解构和剩余模式。

```svelte
{#each items as { id, name, qty }, i (id)}
	<li>{i + 1}: {name} x {qty}</li>
{/each}

{#each objects as { id, ...rest }}
	<li><span>{id}</span><MyComponent {...rest} /></li>
{/each}

{#each items as [id, ...rest]}
	<li><span>{id}</span><MyComponent values={rest} /></li>
{/each}
```

## 不带条目的 each 块

```svelte

{#each expression}...{/each}
```

```svelte

{#each expression, index}...{/each}
```

如果你只想把某内容渲染 `n` 次，可以省略 `as` 部分：

```svelte

<div class="chess-board">
	{#each { length: 8 }, rank}
		{#each { length: 8 }, file}
			<div class:black={(rank + file) % 2 === 1}></div>
		{/each}
	{/each}
</div>

<style>
	.chess-board {
		display: grid;
		grid-template-columns: repeat(8, 1fr);
		grid-template-rows: repeat(8, 1fr);
		border: 1px solid black;
		aspect-ratio: 1;

		.black {
			background: black;
		}
	}
</style>
```

<a id="Else-blocks"></a>
## Else 块

```svelte

{#each expression as name}...{:else}...{/each}
```

each 块也可以有 `{:else}` 子句，在列表为空时渲染。

```svelte
{#each todos as todo}
	<p>{todo.text}</p>
{:else}
	<p>No tasks today!</p>
{/each}
```

## 核心要点总结

- `{#each}` 遍历数组、类数组对象或可迭代对象，可获取索引。
- 带键 each 块用 `(key)` 唯一标识条目，实现智能插入、移动和删除。
- 支持解构与剩余模式；省略 `as` 可重复渲染 n 次。
- `{:else}` 子句在列表为空（或值为 null/undefined）时渲染。

---

# <a id="doc-03-template-syntax-04-key"></a>{#key ...}（键块）

```svelte

{#key expression}...{/key}
```

当表达式的值变化时，键块会销毁并重新创建其内容。包裹组件时，这会导致组件被重新实例化和初始化：

```svelte
{#key value}
	<Component />
{/key}
```

如果你希望值变化时触发过渡，键块也很有用：

```svelte
{#key value}
	<div transition:fade>{value}</div>
{/key}
```

可以通过数组追踪多个值——下面这个组件会在 `a`、`b` 或 `c` 任一变化时重新创建，因为它们都会导致数组本身被重新计算：

```svelte
{#key [a, b, c]}
	<Component />
{/key}
```

## 核心要点总结

- `{#key expression}` 在表达式值变化时销毁并重建内容。
- 包裹组件时可强制重新实例化与初始化。
- 适合值变化时重播过渡；可用数组追踪多个依赖值。

---

# <a id="doc-03-template-syntax-05-await"></a> {#await ...}（异步块）

```svelte

{#await expression}...{:then name}...{:catch name}...{/await}
```

```svelte

{#await expression}...{:then name}...{/await}
```

```svelte

{#await expression then name}...{/await}
```

```svelte

{#await expression catch name}...{/await}
```

Await 块让你根据 [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) 的三种可能状态分支渲染：待定（pending）、已完成（fulfilled）或已拒绝（rejected）。

```svelte
{#await promise}
	
	<p>waiting for the promise to resolve...</p>
{:then value}
	
	<p>The value is {value}</p>
{:catch error}
	
	<p>Something went wrong: {error.message}</p>
{/await}
```

> [!NOTE] 服务端渲染期间只渲染待定分支。
>
> 如果提供的表达式不是 `Promise`，则只渲染 `:then` 分支，服务端渲染时也是如此。

如果 Promise 被拒绝时不需要渲染任何内容（或不可能出错），可以省略 `catch` 块。

```svelte
{#await promise}
	
	<p>waiting for the promise to resolve...</p>
{:then value}
	
	<p>The value is {value}</p>
{/await}
```

如果不关心待定状态，也可以省略初始块。

```svelte
{#await promise then value}
	<p>The value is {value}</p>
{/await}
```

类似地，如果只想显示错误状态，可以省略 `then` 块。

```svelte
{#await promise catch error}
	<p>The error is {error}</p>
{/await}
```

> [!NOTE] 可以把 `#await` 与 [`import(...)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import) 配合，实现组件的懒加载渲染：
>
> ```svelte
> {#await import('./Component.svelte') then { default: Component }}
> 	<Component />
> {/await}
> ```

## 核心要点总结

- `{#await}` 根据 Promise 的待定、完成、拒绝三种状态分支渲染。
- 服务端渲染只渲染待定分支；非 Promise 表达式只渲染 `:then` 分支。
- `catch`、`then` 与初始待定块均可按需要省略。
- 可配合 `import(...)` 实现组件懒加载。

---

# <a id="doc-03-template-syntax-06-snippet"></a> {#snippet ...}（代码片段）

```svelte

{#snippet name()}...{/snippet}
```

```svelte

{#snippet name(param1, param2, paramN)}...{/snippet}
```

代码片段（snippet）与[渲染标签](@render)是在组件内创建可复用标记块的方式。与其编写像[这样](/playground/untitled#H4sIAAAAAAAAE5VUYW-kIBD9K8Tmsm2yXXRzvQ-s3eR-R-0HqqOQKhAZb9sz_vdDkV1t000vRmHewMx7w2AflbIGG7GnPlK8gYhFv42JthG-m9Gwf6BGcLbVXZuPSGrzVho8ZirDGpDIhldgySN5GpEMez9kaNuckY1ANJZRamRuu2ZnhEZt6a84pvs43mzD4pMsUDDi8DMkQFYCGdkvsJwblFq5uCik9bmJ4JZwUkv1eoknWigX2eGNN6aGXa6bjV8ybP-X7sM36T58SVcrIIV2xVIaA41xeD5kKqWXuqpUJEefOqVuOkL9DfBchGrzWfu0vb-RpTd3o-zBR045Ga3HfuE5BmJpKauuhbPtENlUF2sqR9jqpsPSxWsMrlngyj3VJiyYjJXb1-lMa7IWC-iSk2M5Zzh-SJjShe-siq5kpZRPs55BbSGU5YPyte4vVV_VfFXxVb10dSLf17pS2lM5HnpPxw4Zpv6x-F57p0jI3OKlVnhv5V9wPQrNYQQ9D_f6aGHlC89fq1Z3qmDkJCTCweOGF4VUFSPJvD_DhreVdA0eu8ehJJ5x91dBaBkpWm3ureCFPt3uzRv56d4kdp-2euG38XZ6dsnd3ZmPG9yRBCrzRUvi-MccOdwz3qE-fOZ7AwAhlrtTUx3c76vRhSwlFBHDtoPhefgHX3dM0PkEAAA=)的重复代码……

```svelte
{#each images as image}
	{#if image.href}
		<a href={image.href}>
			<figure>
				<img src={image.src} alt={image.caption} width={image.width} height={image.height} />
				<figcaption>{image.caption}</figcaption>
			</figure>
		</a>
	{:else}
		<figure>
			<img src={image.src} alt={image.caption} width={image.width} height={image.height} />
			<figcaption>{image.caption}</figcaption>
		</figure>
	{/if}
{/each}
```

……你可以写成[这样](/playground/untitled#H4sIAAAAAAAAE5VUYW-bMBD9KxbRlERKY4jWfSA02n5H6QcXDmwVbMs-lnaI_z6D7TTt1moTAnPvzvfenQ_GpBEd2CS_HxPJekjy5IfWyS7BFz0b9id0CM62ajDVjBS2MkLjqZQldoBE9KwFS-7I_YyUOPqlRGuqnKw5orY5pVpUduj3mitUln5LU3pI0_UuBp9FjTwnDr9AHETLMSeHK6xiGoWSLi9yYT034cwSRjohn17zcQPNFTs8s153sK9Uv_Yh0-5_5d7-o9zbD-UqCaRWrllSYZQxLw_HUhb0ta-y4NnJUxfUvc7QuLJSaO0a3oh2MLBZat8u-wsPnXzKQvTtVVF34xK5d69ThFmHEQ4SpzeVRediTG8rjD5vBSeN3E5JyHh6R1DQK9-iml5kjzQUN_lSgVU8DhYLx7wwjSvRkMDvTjiwF4zM1kXZ7DlF1eN3A7IG85e-zRrYEjjm0FkI4Cc7Ripm0pHOChexhcWXzreeZyRMU6Mk3ljxC9w4QH-cQZ_b3T5pjHxk1VNr1CDrnJy5QDh6XLO6FrLNSRb2l9gz0wo3S6m7HErSgLsPGMHkpDZK31jOanXeHPQz-eruLHUP0z6yTbpbrn223V70uMXNSpQSZjpL0y8hcxxpNqA6_ql3BQAxlxvfpQ_uT9GrWjQC6iRHM8D0MP0GQsIi92QEAAA=)：

```svelte
{#snippet figure(image)}
	<figure>
		<img src={image.src} alt={image.caption} width={image.width} height={image.height} />
		<figcaption>{image.caption}</figcaption>
	</figure>
{/snippet}

{#each images as image}
	{#if image.href}
		<a href={image.href}>
			{@render figure(image)}
		</a>
	{:else}
		{@render figure(image)}
	{/if}
{/each}
```

与函数声明一样，代码片段可以有任意数量的参数，参数可以有默认值，也可以对每个参数解构。但不能使用剩余参数。


## 代码片段作用域

代码片段可以在组件内任何地方声明。它们可以引用自身之外声明的值，例如在 `<script>` 标签或 `{#each ...}` 块中……

```svelte

<script>
	let { message = `it's great to see you!` } = $props();
</script>

{#snippet hello(name)}
	<p>hello {name}! {message}!</p>
{/snippet}

{@render hello('alice')}
{@render hello('bob')}
```

……并且它们对同一词法作用域中的所有内容"可见"（即兄弟节点及其子节点）：

```svelte
<div>
	{#snippet x()}
		{#snippet y()}...{/snippet}

		
		{@render y()}
	{/snippet}

	
	{@render y()}
</div>


{@render x()}
```

代码片段可以引用自身和其他代码片段：

```svelte

{#snippet blastoff()}
	<span>🚀</span>
{/snippet}

{#snippet countdown(n)}
	{#if n > 0}
		<span>{n}...</span>
		{@render countdown(n - 1)}
	{:else}
		{@render blastoff()}
	{/if}
{/snippet}

{@render countdown(10)}
```

## 把代码片段传给组件


### 显式属性

在模板中，代码片段和任何其他值一样，因此可以作为属性传给组件：

```svelte

<script>
	import Table from './Table.svelte';

	const fruits = [
		{ name: 'apples', qty: 5, price: 2 },
		{ name: 'bananas', qty: 10, price: 1 },
		{ name: 'cherries', qty: 20, price: 0.5 }
	];
</script>

{#snippet header()}
	<th>fruit</th>
	<th>qty</th>
	<th>price</th>
	<th>total</th>
{/snippet}

{#snippet row(d)}
	<td>{d.name}</td>
	<td>{d.qty}</td>
	<td>{d.price}</td>
	<td>{d.qty * d.price}</td>
{/snippet}

<Table data={fruits} +++{header} {row}+++ />
```

```svelte

<script>
	let { data, header, row } = $props();
</script>

<table>
	{#if header}
		<thead>
			<tr>{@render header()}</tr>
		</thead>
	{/if}

	<tbody>
		{#each data as d}
			<tr>{@render row(d)}</tr>
		{/each}
	</tbody>
</table>

<style>
	table {
		text-align: left;
		border-spacing: 0;
	}

	tbody tr:nth-child(2n+1) {
		background: ButtonFace;
	}

	table :global(th), table :global(td) {
		padding: 0.5em;
	}
</style>
```

可以把它理解为向组件传递内容而非数据。这个概念类似于 Web 组件中的插槽。


### 隐式属性

为方便编写，直接在组件*内部*声明的代码片段会隐式成为该组件*上*的属性：

```svelte

<script>
	import Table from './Table.svelte';

	const fruits = [
		{ name: 'apples', qty: 5, price: 2 },
		{ name: 'bananas', qty: 10, price: 1 },
		{ name: 'cherries', qty: 20, price: 0.5 }
	];
</script>

<Table data={fruits}>
	{#snippet header()}
		<th>fruit</th>
		<th>qty</th>
		<th>price</th>
		<th>total</th>
	{/snippet}

	{#snippet row(d)}
		<td>{d.name}</td>
		<td>{d.qty}</td>
		<td>{d.price}</td>
		<td>{d.qty * d.price}</td>
	{/snippet}
</Table>
```

```svelte

<script>
	let { data, header, row } = $props();
</script>

<table>
	{#if header}
		<thead>
			<tr>{@render header()}</tr>
		</thead>
	{/if}

	<tbody>
		{#each data as d}
			<tr>{@render row(d)}</tr>
		{/each}
	</tbody>
</table>

<style>
	table {
		text-align: left;
		border-spacing: 0;
	}

	tbody tr:nth-child(2n+1) {
		background: ButtonFace;
	}

	table :global(th), table :global(td) {
		padding: 0.5em;
	}
</style>
```

### 隐式 `children` 代码片段

组件标签内*不是*代码片段声明的任何内容都会隐式成为 `children` 代码片段的一部分：

```svelte

<script>
	import Button from './Button.svelte';
</script>

<Button>click me</Button>
```

```svelte

<script>
	let { children } = $props();
</script>


<button>{@render children()}</button>
```

> [!NOTE] 注意，如果组件内部还有内容，就不能同时拥有名为 `children` 的属性——因此应避免使用这个名称的属性

### 可选代码片段属性

你可以把代码片段属性声明为可选的。可以用可选链式调用在未设置代码片段时不渲染任何内容……

```svelte
<script>
    let { children } = $props();
</script>

{@render children?.()}
```

……或者用 `#if` 块渲染回退内容：

```svelte
<script>
    let { children } = $props();
</script>

{#if children}
    {@render children()}
{:else}
    fallback content
{/if}
```

## 代码片段类型标注

代码片段实现从 `'svelte'` 导入的 `Snippet` 接口：

```svelte
<script lang="ts">
	import type { Snippet } from 'svelte';

	interface Props {
		data: any[];
		children: Snippet;
		row: Snippet<[any]>;
	}

	let { data, children, row }: Props = $props();
</script>
```

这样，如果没有提供 `data` 属性和 `row` 代码片段就使用该组件，就会出现红色波浪线。注意，传给 `Snippet` 的类型参数是一个元组，因为代码片段可以有多个参数。

可以通过声明泛型进一步收紧类型，让 `data` 和 `row` 指向同一个类型：

```svelte
<script lang="ts" generics="T">
	import type { Snippet } from 'svelte';

	let {
		data,
		children,
		row
	}: {
		data: T[];
		children: Snippet;
		row: Snippet<[T]>;
	} = $props();
</script>
```

## 导出代码片段

在 `.svelte` 文件顶层声明的代码片段可以从 `<script module>` 导出，供其他组件使用，前提是它们没有引用非模块 `<script>` 中的任何声明（无论是直接引用，还是通过其他代码片段间接引用）：

```svelte

<script>
	import { add } from './snippets.svelte';
</script>

{@render add(1, 2)}

```

```svelte

<script module>
	export { add };
</script>

{#snippet add(a, b)}
	{a} + {b} = {a + b}
{/snippet}
```

> [!NOTE]  
> 这需要 Svelte 5.5.0 或更高版本

## 编程式代码片段

可以用 [`createRawSnippet`](svelte#createRawSnippet) API 以编程方式创建代码片段。这面向高级使用场景。

## 代码片段与插槽

在 Svelte 4 中，可以通过[插槽](legacy-slots)向组件传递内容。代码片段更强大、更灵活，因此插槽在 Svelte 5 中已被弃用。

## 核心要点总结

- 代码片段（snippet）配合 `{@render}` 创建可复用标记块，支持参数、默认值与解构，不支持剩余参数。
- 代码片段对同一词法作用域可见，可引用自身与其他代码片段。
- 可作为显式属性传给组件；在组件内部直接声明的代码片段会隐式成为组件属性。
- 组件标签内的非代码片段内容隐式组成 `children` 代码片段。
- 用 `Snippet` / `Snippet<[T]>` 接口标注类型；顶层代码片段可从 `<script module>` 导出（5.5+）。
- 可用 `createRawSnippet` 编程式创建；Svelte 5 中插槽已被代码片段取代。

---

# <a id="doc-03-template-syntax-07-render"></a>{@render ...}（渲染代码片段）

要渲染一个[代码片段](snippet)，使用 `{@render ...}` 标签。

```svelte
{#snippet sum(a, b)}
	<p>{a} + {b} = {a + b}</p>
{/snippet}

{@render sum(1, 2)}
{@render sum(3, 4)}
{@render sum(5, 6)}
```

表达式可以是 `sum` 这样的标识符，也可以是任意 JavaScript 表达式：

```svelte
{@render (cool ? coolSnippet : lameSnippet)()}
```

## 可选代码片段

如果代码片段可能未定义——例如它是传入的属性——可以用可选链式调用，只在它*确实*定义时才渲染：

```svelte
{@render children?.()}
```

也可以用带 `:else` 子句的 [`{#if ...}`](if) 块来渲染回退内容：

```svelte
{#if children}
	{@render children()}
{:else}
	<p>fallback content</p>
{/if}
```

## 核心要点总结

- `{@render ...}` 用于渲染代码片段，表达式可为标识符或任意 JavaScript 表达式。
- 代码片段可能未定义时，可用可选链 `?.()` 或 `{#if}...{:else}` 提供回退内容。

---

# <a id="doc-03-template-syntax-08-html"></a>{@html ...}（原始 HTML）

要向组件注入原始 HTML，使用 `{@html ...}` 标签：

```svelte
<article>
	{@html content}
</article>
```

> [!NOTE] 务必对传入的字符串进行转义，或只填入你可控的值，以防止 [XSS 攻击](https://owasp.org/www-community/attacks/xss/)。永远不要渲染未经净化处理的内容。

表达式应为合法的独立 HTML——下面这段无法工作，因为 `</div>` 不是合法 HTML：

```svelte
{@html '<div>'}content{@html '</div>'}
```

它也不会编译 Svelte 代码。

## 样式

以这种方式渲染的内容对 Svelte 是"不可见的"，因此不会获得[作用域样式](scoped-styles)。换句话说，下面这段不会生效，`a` 和 `img` 的样式会被视为未使用：

```svelte
<article>
	{@html content}
</article>

<style>
	article {
		a { color: hotpink }
		img { width: 100% }
	}
</style>
```

应改用 `:global` 修饰符来作用于 `<article>` 内的所有内容：

```svelte
<style>
	article +++:global+++ {
		a { color: hotpink }
		img { width: 100% }
	}
</style>
```

## 核心要点总结

- `{@html ...}` 注入原始 HTML，表达式必须是合法的独立 HTML，且不编译 Svelte 代码。
- 必须转义或净化内容以防 XSS。
- 注入内容不获得作用域样式，需用 `:global` 选择器为其设置样式。

---

# <a id="doc-03-template-syntax-09-attach"></a>{@attach ...}（附加）

附加（attachment）是在元素挂载到 DOM 时、或函数内读取的[状态](\$state)更新时，在[副作用](\$effect)中运行的函数。

它们可以选择返回一个函数，在附加重新运行之前、或元素之后从 DOM 移除时调用。

> [!NOTE]  
> 附加在 Svelte 5.29 及更高版本中可用。

```svelte

<script>
	/** @type {import('svelte/attachments').Attachment} */
	function myAttachment(element) {
		console.log(element.nodeName); // 'DIV'

		return () => {
			console.log('cleaning up');
		};
	}
</script>

<div {@attach myAttachment}>...</div>
```

一个元素可以有任意数量的附加。


## 附加工厂

一个有用的模式是让函数（如本例中的 `tooltip`）*返回*一个附加（[演示](/playground/untitled#H4sIAAAAAAAAE3VT0XLaMBD8lavbDiaNCUlbHhTItG_5h5AH2T5ArdBppDOEMv73SkbGJGnH47F9t3un3TsfMyO3mInsh2SW1Sa7zlZKo8_E0zHjg42pGAjxBPxp7cTvUHOMldLjv-IVGUbDoUw295VTlh-WZslqa8kxsLL2ACtHWxh175NffnQfAAGikSGxYQGfPEvGfPSIWtOH0TiBVo2pWJEBJtKhQp4YYzjG9JIdcuMM5IZqHMPioY8vOSA997zQoevf4a7heO7cdp34olRiTGr07OhwH1IdoO2A7dLMbwahZq6MbRhKZWqxk7rBxTGVbuHmhCgb5qDgmIx_J6XtHHukHTrYYqx_YpzYng8aO4RYayql7hU-1ZJl0akqHBE_D9KLolwL-Dibzc7iSln9XjtqTF1UpMkJ2EmXR-BgQErsN4pxIJKr0RVO1qrxAqaTO4fbc9bKulZm3cfDY3aZDgvFGErWjmzhN7KmfX5rXyDeX8Pt1mU-hXjdBOrtuB97vK4GPUtmJ41XcRMEGDLD8do0nJ73zhUhSlyRw0t3vPqD8cjfLs-axiFgNBrkUd9Ulp50c-GLxlXAVlJX-ffpZyiSn7H0eLCUySZQcQdXlxj4El0Yv_FZvIKElqqGTruVLhzu7VRKCh22_5toOyxsWqLwwzK-cCbYNdg-hy-p9D7sbiZWUnts_wLUOF3CJgQAAA==)）：

```svelte

<script>
	import tippy from 'tippy.js';

	let content = $state('Hello!');

	/**
	 * @param {string} content
	 * @returns {import('svelte/attachments').Attachment}
	 */
	function tooltip(content) {
		return (element) => {
			const tooltip = tippy(element, { content });
			return tooltip.destroy;
		};
	}
</script>

<input bind:value={content} />

<button {@attach tooltip(content)}>
	Hover me
</button>
```

因为 `tooltip(content)` 表达式在[副作用](\$effect)中运行，所以 `content` 变化时附加会被销毁并重建。附加函数首次运行时*内部*读取的任何状态变化也会产生相同的行为。（如果这不是你想要的，见[控制附加何时重新运行](#Controlling-when-attachments-re-run)。）


## 内联附加

附加也可以内联创建（[演示](/playground/untitled#H4sIAAAAAAAAE71Wf3OaWBT9KoyTTnW3MS-I3dYmnWXVtnRAazRJzbozRSQEApiRhwKO333vuY8m225m_9yZGOT9OPfcc84D943UTfxGr_G7K6Xr3TVeNW7D2M8avT_3DVk-YAoDNF4vNB8e2tnWjyXGlm7mPzfurVPpp5JgGmeZtwkf5PtFupCxLzVvHa832rl2lElX-s2Xm2DZFNqp_hs-rZetd4v07ORpT3qmQHu7MF2td0BZp8k6z_xkvfXP902_pZ2_1_aYWEiqm0kN8I4r79qbdZ6umnq3q_2iNf22F4dE6qt2oimwdpim_uY6XMm7Fuo-IQT_iTD_CeGTHwZ38ieIJUFQRxirR1Xf39Dw0X5z0I72Af4tD61vvPNwWKQnqmfPTbduhsEd2J3vO_oBd3dc6fF2X7umNdWGf0vBRhSS6qoV7cCXfTXWfKmvWG61_si_vfU92Wz-E4RhsLhNIYinsox9QKGVd8-tuACCeKXRX12P-T_eKf7fhTq0Hvt-f3ailtSeoxJHRo1-58NoPe1UiBc1hkL8Yeh45y_vQ3mcuNl9T8s3cXPRWLnS7YWJG_gn2Tb4tUjid8jua-PVl08j_ab8I14mH8Llx0s5Tz5Err4ql52r_GYg0mVy1bEGZuD0ze64b5TWYFiM-16wSuJ4JT5vfVpDcztrcG_YkRU4s6HxufzDWF4XuVeJ1P10IbzBemt3Vp1V2e04ZXfrJd7Wicyd039brRIv_RIVu_nXi7X1cfL2sy66ztToUp1TO7qJ7NlwZ0f30pld5qNSVE5o6PbMojFHjgZB7oSicPpGteyLclQap7SvY0dXtM_LR1NT2JFHey3aaxa0VxCeYJ7RMHemoiCcgPZV9pR7o7kgcOjeGliYk9hjDZx8FAq6enwlTPSZj_vYPw9Il64dXdIY8ZmapzwfEd8-1ZyaxWhqkIZOibXUd-6Upqi1pD4uMicCV1GA_7zi73UN8BaF4sC8peJtMjfmjbHZBFwq5ov50qRaE0l96NZggnW4KqypYRAW-uhSz9ADvklwJF2J-5W0Z5fQPBhDX92R6I_0IFxRgDftge4l4dP-gH1hjD7uqU6fsOEZ9UNrCdPB-nys6uXgY6O3ZMd9sy5T9PghqrWHdjo4jB51CgLiKJaDYYA-7WgYONf1FbjkI-mE3EAfUY_rijfuJ_CVPaR50oe9JF7Q0pI8Dw3osxxYHdYPGbp2CnwHF8KvwJv2wEv0Z3ilQI6U9uwbZxbYJXvEmjjQjjCHkvNLvNg3yhzXQd1olamsT4IRrZmX0MUDpwL7R8zzHj7pSh9hPHFSHjLezKqAST51uC5zmtQ87skDUaneLokT5RbXkPWSYz53Abgjc8_o4KFGUZ-Hgv2Z1l5OTYM9D-HfUD0L-EwxH5wRnIG61gS-khfgY1bq7IAP_DA4l5xRuh9xlm8yGjutc8t-wHtkhWv3hc7aqGwiK5KzgvM5xRkZYn193uEln-su55j1GaIv7oM4iPrsVHiG0Dx7TR9-1lBfqFdwfvSd5LNL5xyZVp5NoHFZ57FkfiF6vKs4k5zvIfrX5xX6MXmt0gM5MTu8DjnhukrHHzTRd3jm0dma0_f_x5cxP9f4jBdqHvmbq2fUjzqcKh2Cp-yWj9ntcHanXmBXxhu7Q--eyjhfNFpaV7zgz4nWEUb7zUOhpevjjf_gu_KZ99pxFlZ-T3sttkmYqrco_26q35v0Ewzv5EZPbnL_8BfduWGMnyyN3q0bZ_7hb_7KG_L4CQAA))：

```svelte

<canvas
	width={32}
	height={32}
	{@attach (canvas) => {
		const context = canvas.getContext('2d');

		$effect(() => {
			context.fillStyle = color;
			context.fillRect(0, 0, canvas.width, canvas.height);
		});
	}}
></canvas>
```

> [!NOTE]  
> 嵌套的副作用在 `color` 变化时运行，而外层副作用（调用 `canvas.getContext(...)` 的地方）只运行一次，因为它不读取任何响应式状态。

## 条件附加

像 `false` 或 `undefined` 这样的假值会被当作没有附加，从而实现条件使用：

```svelte
<div {@attach enabled && myAttachment}>...</div>
```


## 把附加传给组件

在组件上使用时，`{@attach ...}` 会创建一个键为 [`Symbol`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) 的属性。如果组件随后把属性[展开](/tutorial/svelte/spread-props)到某个元素上，该元素就会收到这些附加。

这让你能创建增强元素的*包装组件*（[演示](/playground/untitled#H4sIAAAAAAAAE3VUS3ObMBD-KxvajnFqsJM2PhA7TXrKob31FjITAbKtRkiMtDhJPfz3LiAMdpxhGJvdb1_fPnaeYjn3Iu-WIbJ04028lZDcetHDzsO3olbVApI74F1RhHbLJdayhFl-Sp5qhVwhufEWNjWiwJtYxSjyQhsEFEXxBiujcxg1_8O_dnQ9APwsEbVyiHDafjrvDZCgkiO4MLCEzxYZcn90z6XUZ6OxA61KlaIgV6i1pFC-sxjDrlbHaDiWRoGvdMbHsLzp5DES0mJnRxGaRBvcBHb7yFUTCQeunEWYcYtGv12TqgFUDbCK1WLaM6IWQhUlQiJUFm2ZLPly51xXMG0Rjoyd69C7UqqG2nu95QZyXvtvLVpri2-SN4hoLXXCZFfhQ8aQBU1VgdEaH_vSgyBZR_BpPp_vi0tY-rw2ulRZkGqpTQRbZvwa2BPgFC8bgbw31CbjJjAsE6WNYBZeGp7vtQXLMqHWnZx-5kM1TR5ycpkZXQR2wzL94l8Ur1C_3-g168SfQf1MyfRi3LW9fs77emJEw5QV9SREoLTq06tcczq7d6xEUcJX2vAhO1b843XK34e5unZEMBr15ekuKEusluWAF8lXhE2ZTP2r2RcIHJ-163FPKerCgYJLOB9i4GvNwviI5-gAQiFFBk3tBTOU3HFXEk0R8o86WvUD64aINhv5K3oRmpJXkw8uxMG6Hh6JY9X7OwGSqfUy9tDG3sHNoEi0d_d_fv9qndxRU0VClFqo3KVo3U655Hnt1PXB3Qra2Y2QGdEwgTAMCxopsoxOe6SD0gD8movDhT0LAnhqlE8gVCpLWnRoV7OJCkFAwEXitrYL1W7p7pbiE_P7XH6E_rihODm5s52XtiH9Ekaw0VgI9exadWL1uoEYjPtg2672k5szsxbKyWB2fdT0w5Y_0hcT8oXOlRetmLS8-g-6TLXXQgYAAA==)）：

```svelte

<script>
	/** @type {import('svelte/elements').HTMLButtonAttributes} */
	let { children, ...props } = $props();
</script>


<button {...props}>
	{@render children?.()}
</button>
```

```svelte

<script>
	import tippy from 'tippy.js';
	import Button from './Button.svelte';

	let content = $state('Hello!');

	/**
	 * @param {string} content
	 * @returns {import('svelte/attachments').Attachment}
	 */
	function tooltip(content) {
		return (element) => {
			const tooltip = tippy(element, { content });
			return tooltip.destroy;
		};
	}
</script>

<input bind:value={content} />

<Button {@attach tooltip(content)}>
	Hover me
</Button>
```

<a id="Controlling-when-attachments-re-run"></a>
## 控制附加何时重新运行

与[动作](use)不同，附加是完全响应式的：`{@attach foo(bar)}` 会在 `foo` *或* `bar`（或 `foo` 内部读取的任何状态）变化时重新运行：

```js
// @errors: 7006 2304 2552
function foo(bar) {
	return (node) => {
		veryExpensiveSetupWork(node);
		update(node, bar);
	};
}
```

在极少数情况下这可能成为问题（例如 `foo` 做了昂贵且不可避免的初始化工作），可以考虑把数据放在函数中传入，并在子副作用中读取：

```js
// @errors: 7006 2304 2552
function foo(+++getBar+++) {
	return (node) => {
		veryExpensiveSetupWork(node);

+++		$effect(() => {
			update(node, getBar());
		});+++
	}
}
```

## 以编程方式创建附加

要给将被展开到组件或元素上的对象添加附加，使用 [`createAttachmentKey`](svelte-attachments#createAttachmentKey)。

## 把动作转换为附加

如果你使用的库只提供动作，可以用 [`fromAction`](svelte-attachments#fromAction) 把它们转换为附加，从而（例如）在组件中使用它们。

## 核心要点总结

- 附加是在元素挂载或其内部状态变化时于副作用中运行的函数，可返回清理函数；5.29+ 可用。
- 支持附加工厂、内联附加与条件附加（假值视为无附加）。
- 组件上的附加以 `Symbol` 键属性传递，展开到元素时生效，可用于包装组件。
- 附加完全响应式；昂贵初始化可通过传入函数并在子副作用读取来控制重跑。
- 可用 `createAttachmentKey` 编程创建附加，`fromAction` 把动作转为附加。

---

# <a id="doc-03-template-syntax-10-const"></a>{@const ...}（局部常量）

> [!NOTE] `{@const x = y}` 是旧版语法——请改用 [`{const x = $derived(y)}`](declaration-tags)

`{@const ...}` 标签定义一个局部常量。

```svelte
{#each boxes as box}
	{@const area = box.width * box.height}
	{box.width} * {box.height} = {area}
{/each}
```

`{@const}` 只能作为块（`{#if ...}`、`{#each ...}`、`{#snippet ...}` 等）、`<Component />` 或 `<svelte:boundary>` 的直接子元素。

## 核心要点总结

- `{@const ...}` 定义局部常量，现已被声明标签 `{const ...}` 取代。
- 只能作为块、组件或 `<svelte:boundary>` 的直接子元素。

---

# <a id="doc-03-template-syntax-11-debug"></a>{@debug ...}（调试标签）

> [!LEGACY]  
> `{@debug ...}` 已弃用。请改用 [`$inspect(...)`](\$inspect#In-templates)，它在脚本和模板中都可用。

`{@debug ...}` 标签提供了 `console.log(...)` 的替代方案。它在指定变量变化时打印其值，并在开发者工具打开时暂停代码执行。

```svelte
<script>
	let user = {
		firstname: 'Ada',
		lastname: 'Lovelace'
	};
</script>

{@debug user}

<h1>Hello {user.firstname}!</h1>
```

`{@debug ...}` 接受逗号分隔的变量名列表（不接受任意表达式）。

```svelte

{@debug user}
{@debug user1, user2, user3}


{@debug user.firstname}
{@debug myArray[0]}
{@debug !isReady}
{@debug typeof user === 'object'}
```

不带任何参数的 `{@debug}` 标签会插入一条 `debugger` 语句，在*任意*状态变化时触发，而不仅限于指定变量。

## 核心要点总结

- `{@debug ...}` 已弃用，应使用 `$inspect(...)`。
- 变量变化时打印值，并在 devtools 打开时暂停执行；只接受逗号分隔的变量名。
- 无参数形式在任意状态变化时触发 `debugger`。

---

# <a id="doc-03-template-syntax-11-declaration-tags"></a> {let/const ...}（声明标签）

声明标签用 `const` 或 `let` 在标记内部定义局部变量：

```svelte

<script>
	let boxes = [{ width: 10, height: 10 }, { width: 15, height: 15 }];
</script>

{#each boxes as box}
	{const area = box.width * box.height}
	{const label = `${box.width} × ${box.height} = ${area}`}

	<p>{label}</p>
{/each}
```

> [!NOTE] 声明标签自 Svelte 5.56 起可用。

> [!NOTE] [`{@const ...}`](@const) 语法被视为旧版——请改用声明标签。

当值需要具有响应性时，可以使用 `$state` 和 `$derived`：

```svelte

<script>
	let user = $state({ name: 'Svelte' });
	let editing = $state(false);
</script>

<p>Hello {user.name}</p>
<button onclick={() => editing = true}>edit name</button>

{#if editing}
	{let name = $state(user.name)}
	{const greeting = $derived(`Hello ${name}`)}

	<hr>
	<input bind:value={name} />
	<p>{greeting}</p>

	<button onclick={() => {
		user.name = name;
		editing = false;
	}}>save</button>
{/if}
```

声明标签可用于组件内任何位置。它们可以引用自身之外声明的值（例如在 `<script>` 标签或 `{#each ...}` 块中），并对同一词法作用域中的所有内容"可见"（即兄弟节点及其子节点）：

```svelte

{const hello = 'hello'}
{hello} 
<div>
	{const hello = 'hi'}
	{hello} 
	<div>
		{hello} 
	</div>
</div>
{hello} 
```

> [!NOTE] 由于声明标签在块的其余内容渲染之前执行，你可以把它们放在使用它们的表达式之后（不过为了可读性，通常不建议这样做）。

## 核心要点总结

- 声明标签 `{const ...}` / `{let ...}` 在标记内定义局部变量，自 Svelte 5.56 起可用。
- 需要响应性时可配合 `$state` 与 `$derived`。
- 声明标签可引用外部值，并对同一词法作用域内的兄弟及后代节点可见。
- 声明标签先于块内其余内容执行，因此可写在引用之后。

---

# <a id="doc-03-template-syntax-12-bind"></a>bind:（绑定）

数据通常向下流动，从父组件到子组件。`bind:` 指令让数据反向流动，从子组件到父组件。

通用语法是 `bind:property={expression}`，其中 `expression` 是一个[*左值*](https://press.rebus.community/programmingfundamentals/chapter/lvalue-and-rvalue/)（即变量或对象属性）。当表达式是与属性同名的标识符时，可以省略表达式——换句话说，下面两种写法等价：

```svelte
<input bind:value={value} />
<input bind:value />
```

Svelte 会创建一个更新绑定值的事件监听器。如果元素已经有同一事件的监听器，该监听器会在绑定值更新之前触发。

大多数绑定是*双向的*，即值的变化会影响元素，反之亦然。少数绑定是*只读的*，即改变它们的值不会影响元素。

<a id="Function-bindings"></a>
## 函数绑定

也可以使用 `bind:property={get, set}`，其中 `get` 和 `set` 是函数，让你执行校验和转换：

```svelte
<input bind:value={
	() => value,
	(v) => value = v.toLowerCase()}
/>
```

对于像[尺寸绑定](#Dimensions)这样的只读绑定，`get` 值应为 `null`：

```svelte
<div
	bind:clientWidth={null, redraw}
	bind:clientHeight={null, redraw}
>...</div>
```

> [!NOTE]  
> 函数绑定在 Svelte 5.9.0 及更高版本中可用。


## `<input bind:value>`

`<input>` 元素上的 `bind:value` 指令绑定输入框的 `value` 属性：

```svelte
<script>
	let message = $state('hello');
</script>

<input bind:value={message} />
<p>{message}</p>
```

对于数字输入框（`type="number"` 或 `type="range"`），值会被强制转换为数字：

```svelte

<script>
	let a = $state(1);
	let b = $state(2);
</script>

<label>
	<input type="number" bind:value={a} min="0" max="10" />
	<input type="range" bind:value={a} min="0" max="10" />
</label>

<label>
	<input type="number" bind:value={b} min="0" max="10" />
	<input type="range" bind:value={b} min="0" max="10" />
</label>

<p>{a} + {b} = {a + b}</p>
```

如果输入框为空或无效（`type="number"` 的情况下），值为 `undefined`。

自 5.6.0 起，如果 `<input>` 有 `defaultValue` 且属于某个表单，表单重置时会恢复到该值而不是空字符串。注意，初次渲染时绑定值优先，除非它是 `null` 或 `undefined`。

```svelte
<script>
	let value = $state('');
</script>

<form>
	<input bind:value defaultValue="not the empty string">
	<input type="reset" value="Reset">
</form>
```

> [!NOTE]  
> 谨慎使用重置按钮，并确保用户不会在提交表单时误点它。

## `<input bind:checked>`

复选框输入框可以用 `bind:checked` 绑定：

```svelte
<label>
	<input type="checkbox" bind:checked={accepted} />
	Accept terms and conditions
</label>
```

自 5.6.0 起，如果 `<input>` 有 `defaultChecked` 属性且属于某个表单，表单重置时会恢复到该值而不是 `false`。注意，初次渲染时绑定值优先，除非它是 `null` 或 `undefined`。

```svelte
<script>
	let checked = $state(true);
</script>

<form>
	<input type="checkbox" bind:checked defaultChecked={true}>
	<input type="reset" value="Reset">
</form>
```

> [!NOTE] 单选输入框应使用 `bind:group` 而不是 `bind:checked`。

## `<input bind:indeterminate>`

复选框可以处于[不确定（indeterminate）](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/indeterminate)状态，与是否勾选无关：

```svelte
<script>
	let checked = $state(false);
	let indeterminate = $state(true);
</script>

<form>
	<input type="checkbox" bind:checked bind:indeterminate>

	{#if indeterminate}
		waiting...
	{:else if checked}
		checked
	{:else}
		unchecked
	{/if}
</form>
```


## `<input bind:group>`

协同工作的输入框可以使用 `bind:group`：

```svelte

<script>
	let tortilla = $state('Plain');

	/** @type {string[]} */
	let fillings = $state([]);
</script>

<h1>Customize your burrito</h1>


<label><input type="radio" bind:group={tortilla} value="Plain" /> Plain</label>
<label><input type="radio" bind:group={tortilla} value="Whole wheat" /> Whole wheat</label>
<label><input type="radio" bind:group={tortilla} value="Spinach" /> Spinach</label>


<label><input type="checkbox" bind:group={fillings} value="Rice" /> Rice</label>
<label><input type="checkbox" bind:group={fillings} value="Beans" /> Beans</label>
<label><input type="checkbox" bind:group={fillings} value="Cheese" /> Cheese</label>
<label><input type="checkbox" bind:group={fillings} value="Guac (extra)" /> Guac (extra)</label>

<p>Tortilla: {tortilla}</p>
<p>Fillings: {fillings.join(', ') || 'None'}</p>

<style>
	label {
		display: block;
	}
</style>
```

> [!NOTE] 复选框组的数组由单个组件实例中已勾选的复选框构成。如果每个复选框各自位于独立组件中，勾选一个会替换数组而不是追加。单选组则可以跨组件工作，只要值通过 [`$bindable`](\$bindable) 属性绑定。

## `<input bind:files>`

在 `type="file"` 的 `<input>` 元素上，可以用 `bind:files` 获取[所选文件的 `FileList`](https://developer.mozilla.org/en-US/docs/Web/API/FileList)。要以编程方式更新文件，必须始终使用 `FileList` 对象。目前 `FileList` 对象无法直接构造，因此需要创建一个新的 [`DataTransfer`](https://developer.mozilla.org/en-US/docs/Web/API/DataTransfer) 对象并从中获取 `files`。

```svelte
<script>
	let files = $state();

	function clear() {
		files = new DataTransfer().files; // null or undefined does not work
	}
</script>

<label for="avatar">Upload a picture:</label>
<input accept="image/png, image/jpeg" bind:files id="avatar" name="avatar" type="file" />
<button onclick={clear}>clear</button>
```

`FileList` 对象也不能修改，所以如果想从列表中删除单个文件，需要创建一个新的 `DataTransfer` 对象并加入要保留的文件。

> [!NOTE] `DataTransfer` 在服务端的 JS 运行时中可能不可用。让绑定到 `files` 的状态保持未初始化，可以避免组件被服务端渲染时可能出现的错误。


## `<select bind:value>`

`<select>` 的值绑定对应所选 `<option>` 的 `value` 属性，它可以是任意值（不只是 DOM 中通常的字符串）。

```svelte
<select bind:value={selected}>
	<option value={a}>a</option>
	<option value={b}>b</option>
	<option value={c}>c</option>
</select>
```

`<select multiple>` 元素的行为类似复选框组。绑定变量是一个数组，每个条目对应一个被选中 `<option>` 的 `value` 属性。

```svelte
<select multiple bind:value={fillings}>
	<option value="Rice">Rice</option>
	<option value="Beans">Beans</option>
	<option value="Cheese">Cheese</option>
	<option value="Guac (extra)">Guac (extra)</option>
</select>
```

当 `<option>` 的值与其文本内容相同时，可以省略该属性。

```svelte
<select multiple bind:value={fillings}>
	<option>Rice</option>
	<option>Beans</option>
	<option>Cheese</option>
	<option>Guac (extra)</option>
</select>
```

可以给 `<select>` 设置默认值：在初始应被选中的 `<option>`（`<select multiple>` 时是多个）上添加 `selected` 属性。如果 `<select>` 属于某个表单，表单重置时会恢复该选择。注意，初次渲染时若绑定值不是 `undefined` 则优先。

```svelte
<select bind:value={selected}>
	<option value={a}>a</option>
	<option value={b} selected>b</option>
	<option value={c}>c</option>
</select>
```

自 5.57.0 起，如果 `<select>` 有 `defaultValue` 且属于某个表单，表单重置时会恢复到该值而不是空字符串。注意，初次渲染时绑定值优先，除非它是 `null` 或 `undefined`。

```svelte
<form>
	<select bind:value defaultValue="b">
		<option>a</option>
		<option>b</option>
		<option>c</option>
	</select>
	<input type="reset" value="Reset">
</form>
```


## `<audio>`

`<audio>` 元素有自己的一组绑定——五个双向的……

- [`currentTime`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/currentTime)
- [`playbackRate`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/playbackRate)
- [`paused`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/paused)
- [`volume`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/volume)
- [`muted`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/muted)

……和七个只读的：

- [`duration`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/duration)
- [`buffered`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/buffered)
- [`seekable`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/seekable)
- [`seeking`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/seeking_event)
- [`ended`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/ended)
- [`readyState`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/readyState)
- [`played`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/played)

```svelte
<audio src={clip} bind:duration bind:currentTime bind:paused></audio>
```

## `<video>`

`<video>` 元素拥有与 [`<audio>`](#audio) 元素完全相同的绑定，另外还有只读的 [`videoWidth`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement/videoWidth) 和 [`videoHeight`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement/videoHeight) 绑定。

## `<img>`

`<img>` 元素有两个只读绑定：

- [`naturalWidth`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/naturalWidth)
- [`naturalHeight`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/naturalHeight)

## `<details bind:open>`

`<details>` 元素支持绑定到 `open` 属性。

```svelte
<details bind:open={isOpen}>
	<summary>How do you comfort a JavaScript bug?</summary>
	<p>You console it.</p>
</details>
```

## `window` 与 `document`

要绑定到 `window` 和 `document` 的属性，见 [`<svelte:window>`](svelte-window) 和 [`<svelte:document>`](svelte-document)。

## Contenteditable 绑定

带有 `contenteditable` 属性的元素支持以下绑定：

- [`innerHTML`](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML)
- [`innerText`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/innerText)
- [`textContent`](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)

> [!NOTE] [`innerText` 与 `textContent` 之间存在细微差异](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent#differences_from_innertext)。

```svelte
<div contenteditable="true" bind:innerHTML={html}></div>
```


<a id="Dimensions"></a>
## 尺寸

所有可见元素都有以下只读绑定，通过 [`ResizeObserver`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) 更新：

- [`clientWidth`](https://developer.mozilla.org/en-US/docs/Web/API/Element/clientWidth)
- [`clientHeight`](https://developer.mozilla.org/en-US/docs/Web/API/Element/clientHeight)
- [`offsetWidth`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/offsetWidth)
- [`offsetHeight`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/offsetHeight)

```svelte

<div bind:offsetWidth={width} bind:offsetHeight={height}>
	<Chart {width} {height} />
</div>
```

还可以绑定到 [`ResizeObserverEntry`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry) 的属性：

- [`contentRect`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/contentRect) —— 描述内容盒的 `DOMRectReadOnly`，`width` 和 `height` 以 CSS 像素表示
- [`contentBoxSize`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/contentBoxSize) —— 以 CSS 像素表示的内容盒尺寸
- [`borderBoxSize`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/borderBoxSize) —— 以 CSS 像素表示的边框盒尺寸，含内边距和边框
- [`devicePixelContentBoxSize`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverEntry/devicePixelContentBoxSize) —— 以设备像素（而非 CSS 像素）表示的内容盒尺寸

后三者是 [`ResizeObserverSize`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserverSize) 对象组成的数组（之所以是数组，是因为元素可能跨多列）。每个对象有 `inlineSize` 和 `blockSize` 属性，遵循元素的书写模式：在水平书写模式下分别对应宽和高；在垂直书写模式下分别对应高和宽。对 SVG 元素，它们描述当前坐标系中的边框盒——内容盒尺寸和边框盒尺寸相同。

这些绑定是只读的，在第一次通知之前为 `undefined`，因此应使用可选链读取：

```svelte

<script>
	/** @type {ResizeObserverSize[] | undefined} */
	let size = $state();
</script>

<div bind:contentBoxSize={size}>Resize the window to update this element's size.</div>
<p>inline: {size?.[0].inlineSize}px; block: {size?.[0].blockSize}px</p>
```

> [!NOTE] `display: inline` 元素没有宽高（具有"固有"尺寸的元素如 `<img>` 和 `<canvas>` 除外），也无法被 `ResizeObserver` 观察。需要把这些元素的 `display` 样式改成其他值，如 `inline-block`。注意 CSS 变换不会触发 `ResizeObserver` 回调。

## bind:this

```svelte

bind:this={dom_node}
```

要获取 DOM 节点的引用，使用 `bind:this`。在组件挂载之前，值为 `undefined`——换句话说，应在副作用或事件处理器中读取，而不是在组件初始化期间：

```svelte
<script>
	/** @type {HTMLCanvasElement} */
	let canvas;

	$effect(() => {
		const ctx = canvas.getContext('2d');
		drawStuff(ctx);
	});
</script>

<canvas bind:this={canvas}></canvas>
```

组件也支持 `bind:this`，让你以编程方式与组件实例交互。

```svelte

<ShoppingCart bind:this={cart} />

<button onclick={() => cart.empty()}> Empty shopping cart </button>
```

```svelte

<script>
	// All instance exports are available on the instance object
	export function empty() {
		// ...
	}
</script>
```

> [!NOTE] 使用[函数绑定](#Function-bindings)时，需要 getter 以确保组件或元素销毁时正确清空值。

## 组件的 bind:*property*

```svelte
bind:property={variable}
```

可以用与元素相同的语法绑定组件属性。

```svelte
<Keypad bind:value={pin} />
```

虽然 Svelte 属性无需绑定也具有响应性，但默认情况下这种响应性只向下流入组件。使用 `bind:property` 可以让组件内部对属性的修改向上回流到组件外。

要把属性标记为可绑定，使用 [`$bindable`](\$bindable) 符文：

```svelte
<script>
	let { readonlyProperty, bindableProperty = $bindable() } = $props();
</script>
```

把属性声明为可绑定意味着它*可以*用 `bind:`，而不是*必须*用 `bind:`。

可绑定属性可以有回退值：

```svelte
<script>
	let { bindableProperty = $bindable('fallback value') } = $props();
</script>
```

这个回退值*仅*在属性*未被*绑定时生效。当属性被绑定且存在回退值时，父组件应提供非 `undefined` 的值，否则会抛出运行时错误。这避免了难以推断、不清楚该用哪个值的情况。

## 核心要点总结

- `bind:` 让数据从子向父流动；语法为 `bind:property={expression}`，同名时可省略表达式。
- 绑定大多双向，少数只读；函数绑定（5.9+）支持校验转换，只读绑定用 `get: null`。
- 表单绑定：`bind:value`（数字输入转为数字、空值 undefined）、`bind:checked`、`bind:indeterminate`、`bind:group`、`bind:files`。
- `select`、`audio`、`video`、`img`、`details`、contenteditable 各有相应绑定；尺寸绑定通过 ResizeObserver 更新且只读。
- `bind:this` 获取 DOM 节点或组件实例引用，需在挂载后读取。
- 组件属性需用 `$bindable` 才可被 `bind:`；有回退值时父组件必须传非 `undefined` 值。

---

# <a id="doc-03-template-syntax-13-use"></a> use:（动作）

> [!NOTE]  
> 在 Svelte 5.29 及更高版本中，建议改用[附加（attachment）](@attach)，它们更灵活、更易于组合。

动作（action）是在元素挂载时调用的函数。它们通过 `use:` 指令添加，通常会使用 `$effect`，以便在元素卸载时清理状态：

```svelte

<script>
	/** @type {import('svelte/action').Action} */
	function myaction(node) {
		// the node has been mounted in the DOM

		$effect(() => {
			// setup goes here

			return () => {
				// teardown goes here
			};
		});
	}
</script>

<div use:myaction>...</div>
```

动作可以接受一个参数：

```svelte

<script>
	/** @type {import('svelte/action').Action} */
	function myaction(node, +++data+++) {
		// ...
	}
</script>

<div use:myaction={+++data+++}>...</div>
```

动作只调用一次（服务端渲染期间不调用）——参数变化时它*不会*重新运行。

> [!LEGACY]  
> 在 `$effect` 符文出现之前，动作可以返回带有 `update` 和 `destroy` 方法的对象，参数变化时 `update` 会用最新值被调用。现在更推荐使用副作用。

## 类型标注

`Action` 接口接受三个可选类型参数：节点类型（如果动作适用于所有元素，可以是 `Element`）、参数类型，以及动作创建的任何自定义事件处理器类型：

```svelte

<script>
	/**
	 * @type {import('svelte/action').Action<
	 * 	HTMLDivElement,
	 * 	undefined,
	 * 	{
	 * 		onswiperight: (e: CustomEvent) => void;
	 * 		onswipeleft: (e: CustomEvent) => void;
	 * 		// ...
	 * 	}
	 * >}
	 */
	function gestures(node) {
		$effect(() => {
			// ...
			node.dispatchEvent(new CustomEvent('swipeleft'));

			// ...
			node.dispatchEvent(new CustomEvent('swiperight'));
		});
	}
</script>

<div
	use:gestures
	onswipeleft={next}
	onswiperight={prev}
>...</div>
```

## 核心要点总结

- 动作在元素挂载时调用，用 `use:` 指令添加；推荐用 `$effect` 处理清理逻辑。
- 动作只调用一次，参数变化不会重跑；服务端渲染时不调用。
- Svelte 5.29+ 推荐使用更灵活的附加（attachment）替代动作。
- `Action` 接口支持标注节点类型、参数类型和自定义事件处理器类型。

---

# <a id="doc-03-template-syntax-14-transition"></a>transition:（过渡指令）

*过渡*由元素因状态变化进入或离开 DOM 而触发。

当某个块（如 `{#if ...}` 块）正在移出时，其中的所有元素（包括自身没有过渡的元素）都会保留在 DOM 中，直到该块内所有过渡完成。

`transition:` 指令表示*双向*过渡，这意味着过渡进行中可以平滑地反向播放。

```svelte
<script>
	+++import { fade } from 'svelte/transition';+++

	let visible = $state(false);
</script>

<button onclick={() => visible = !visible}>toggle</button>

{#if visible}
	<div +++transition:fade+++>fades in and out</div>
{/if}
```

## 局部与全局

过渡默认是局部的。局部过渡只在所属块被创建或销毁时播放，*不会*在父块创建或销毁时播放。

```svelte
{#if x}
	{#if y}
		<p transition:fade>fades in and out only when y changes</p>

		<p transition:fade|global>fades in and out when x or y change</p>
	{/if}
{/if}
```

## 内置过渡

可以从 [`svelte/transition`](svelte-transition) 模块导入一组内置过渡。

## 过渡参数

过渡可以有参数。

（双花括号 `{{curlies}}` 不是特殊语法；它是表达式标签内的对象字面量。）

```svelte
{#if visible}
	<div transition:fade={{ duration: 2000 }}>fades in and out over two seconds</div>
{/if}
```

## 无障碍访问

过渡由 [Web Animations API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API) 驱动，而非 CSS。因此，将 `transition-duration` 和 `animation-duration` 归零的全局 `@media (prefers-reduced-motion: reduce)` 规则对它们没有影响。

可使用 [`prefersReducedMotion`](svelte-motion#prefersReducedMotion) 为请求减少动效的设备相应调整（或完全禁用）过渡。


## 自定义过渡函数

```js
/// copy: false
// @noErrors
transition = (node: HTMLElement, params: any, options: { direction: 'in' | 'out' | 'both' }) => {
	delay?: number,
	duration?: number,
	easing?: (t: number) => number,
	css?: (t: number, u: number) => string,
	tick?: (t: number, u: number) => void
}
```

过渡可以使用自定义函数。如果返回对象有 `css` 函数，Svelte 会为 [Web 动画](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API)生成关键帧。

传给 `css` 的 `t` 参数是应用 [`easing`](svelte-easing) 函数后的过渡进度。*进入*过渡从 `0` 运行到 `1`，*离开*过渡从 `1` 运行到 `0`——换句话说，`1` 是元素的自然状态，如同没有应用过渡一样。像 `elasticOut` 这样的缓动函数会让 `t` 超出这个范围。`u` 参数等于 `1 - t`。

该函数会在过渡开始前被反复调用，每次传入不同的 `t` 和 `u`。

```svelte

<script>
	import { elasticOut } from 'svelte/easing';

	/** @type {boolean} */
	export let visible;

	/**
	 * @param {HTMLElement} node
	 * @param {{ delay?: number, duration?: number, easing?: (t: number) => number }} params
	 */
	function whoosh(node, params) {
		const existingTransform = getComputedStyle(node).transform.replace('none', '');

		return {
			delay: params.delay || 0,
			duration: params.duration || 400,
			easing: params.easing || elasticOut,
			css: (t, u) => `transform: ${existingTransform} scale(${t})`
		};
	}
</script>

{#if visible}
	<div in:whoosh>whooshes in</div>
{/if}
```

自定义过渡函数也可以返回 `tick` 函数，在过渡*进行中*用相同的 `t` 和 `u` 参数调用。

> [!NOTE] 如果可以用 `css` 代替 `tick`，就这样做——Web 动画可以脱离主线程运行，避免低端设备上的卡顿。

```svelte

<script>
	export let visible = false;

	/**
	 * @param {HTMLElement} node
	 * @param {{ speed?: number }} params
	 */
	function typewriter(node, { speed = 1 }) {
		const valid = node.childNodes.length === 1 && node.childNodes[0].nodeType === Node.TEXT_NODE;

		if (!valid) {
			throw new Error(`This transition only works on elements with a single text node child`);
		}

		const text = node.textContent;
		const duration = text.length / (speed * 0.01);

		return {
			duration,
			tick: (t) => {
				const i = ~~(text.length * t);
				node.textContent = text.slice(0, i);
			}
		};
	}
</script>

{#if visible}
	<p in:typewriter={{ speed: 1 }}>The quick brown fox jumps over the lazy dog</p>
{/if}
```

如果过渡返回函数而非过渡对象，该函数会在下一个微任务中调用。这允许多个过渡相互协调，实现[交叉淡入淡出](/tutorial/deferred-transitions)。

过渡函数还接收第三个参数 `options`，其中包含过渡相关信息。

`options` 对象中的可用值：

- `direction` —— 根据过渡类型为 `in`、`out` 或 `both` 之一

## 过渡事件

带过渡的元素除了标准 DOM 事件外，还会派发以下事件：

- `introstart`
- `introend`
- `outrostart`
- `outroend`

```svelte
{#if visible}
	<p
		transition:fly={{ y: 200, duration: 2000 }}
		onintrostart={() => (status = 'intro started')}
		onoutrostart={() => (status = 'outro started')}
		onintroend={() => (status = 'intro ended')}
		onoutroend={() => (status = 'outro ended')}
	>
		Flies in and out
	</p>
{/if}
```

## 核心要点总结

- 过渡由元素进入/离开 DOM 触发；块移出时会等内部所有过渡完成。  
  |  |  |  
  | --- | --- |
- `transition:` 是双向过渡，可平滑反向；默认局部，`|global` 修饰符使其响应父块变化。
- 内置过渡从 `svelte/transition` 导入，支持参数（双花括号为对象字面量）。
- 过渡由 Web Animations API 驱动，不受 CSS `prefers-reduced-motion` 规则影响，需用 `prefersReducedMotion`。
- 自定义过渡函数返回 `css` 或 `tick`；返回函数会在微任务中调用以支持交叉过渡；`options.direction` 提供方向信息。
- 过渡元素派发 `introstart`、`introend`、`outrostart`、`outroend` 事件。

---

# <a id="doc-03-template-syntax-15-in-and-out"></a>in: 与 out:

`in:` 和 `out:` 指令与 [`transition:`](transition) 相同，区别在于产生的过渡不是双向的——如果块在过渡进行中被移出（outro），`in` 过渡会继续"播放"而不与 `out` 过渡一起反向进行。如果移出过渡被中止，过渡会从头重新开始。

```svelte
<script>
  import { fade, fly } from 'svelte/transition';

  let visible = $state(false);
</script>

<label>
  <input type="checkbox" bind:checked={visible}>
  visible
</label>

{#if visible}
	<div in:fly={{ y: 200 }} out:fade>flies in, fades out</div>
{/if}
```

## 核心要点总结

- `in:` 与 `out:` 分别指定进入和离开过渡，不同于 `transition:` 的双向过渡。
- 块在过渡中被移出时，`in` 过渡继续播放而非反向；离开过渡中止后会从头重播。

---

# <a id="doc-03-template-syntax-16-animate"></a>animate:（动画指令）

当[带键 each 块](each#Keyed-each-blocks)的内容重新排序时会触发动画。元素添加或删除时不会运行动画，只有当已有数据项在 each 块中的索引变化时才运行。动画指令必须位于带键 each 块的_直接_子元素上。

动画可以使用 Svelte 的[内置动画函数](svelte-animate)或[自定义动画函数](#Custom-animation-functions)。

```svelte

{#each list as item, index (item)}
	<li animate:flip>{item}</li>
{/each}
```

## 动画参数

和动作、过渡一样，动画可以有参数。

（双花括号 `{{curlies}}` 不是特殊语法；它是表达式标签内的对象字面量。）

```svelte
{#each list as item, index (item)}
	<li animate:flip={{ delay: 500 }}>{item}</li>
{/each}
```


<a id="Custom-animation-functions"></a>
## 自定义动画函数

```js
/// copy: false
// @noErrors
animation = (node: HTMLElement, { from: DOMRect, to: DOMRect } , params: any) => {
	delay?: number,
	duration?: number,
	easing?: (t: number) => number,
	css?: (t: number, u: number) => string,
	tick?: (t: number, u: number) => void
}
```

动画可以使用自定义函数，它接收 `node`、一个 `animation` 对象以及任意 `parameters` 作为参数。`animation` 参数包含 `from` 和 `to` 属性，各自是一个 [DOMRect](https://developer.mozilla.org/en-US/docs/Web/API/DOMRect#Properties)，描述元素在起始位置和结束位置的几何形状。`from` 是元素起始位置的 DOMRect，`to` 是列表重排、DOM 更新后元素最终位置的 DOMRect。

如果返回对象有 `css` 方法，Svelte 会创建一个在该元素上播放的 [Web 动画](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API)。

传给 `css` 的 `t` 参数是应用 `easing` 函数后从 `0` 变化到 `1` 的值。`u` 参数等于 `1 - t`。

该函数会在动画开始前被反复调用，每次传入不同的 `t` 和 `u`。

```svelte

<script>
	import { cubicOut } from 'svelte/easing';

	/**
	 * @param {HTMLElement} node
	 * @param {{ from: DOMRect; to: DOMRect }} states
	 * @param {any} params
	 */
	function whizz(node, { from, to }, params) {
		const dx = from.left - to.left;
		const dy = from.top - to.top;

		const d = Math.sqrt(dx * dx + dy * dy);

		return {
			delay: 0,
			duration: Math.sqrt(d) * 120,
			easing: cubicOut,
			css: (t, u) => `transform: translate(${u * dx}px, ${u * dy}px) rotate(${t * 360}deg);`
		};
	}
</script>

{#each list as item, index (item)}
	<div animate:whizz>{item}</div>
{/each}
```

自定义动画函数也可以返回 `tick` 函数，在动画*进行中*用相同的 `t` 和 `u` 参数调用。

> [!NOTE] 如果可以用 `css` 代替 `tick`，就这样做——Web 动画可以脱离主线程运行，避免低端设备上的卡顿。

```svelte

<script>
	import { cubicOut } from 'svelte/easing';

	/**
	 * @param {HTMLElement} node
	 * @param {{ from: DOMRect; to: DOMRect }} states
	 * @param {any} params
	 */
	function whizz(node, { from, to }, params) {
		const dx = from.left - to.left;
		const dy = from.top - to.top;

		const d = Math.sqrt(dx * dx + dy * dy);

		return {
			delay: 0,
			duration: Math.sqrt(d) * 120,
			easing: cubicOut,
			tick: (t, u) => Object.assign(node.style, { color: t > 0.5 ? 'Pink' : 'Blue' })
		};
	}
</script>

{#each list as item, index (item)}
	<div animate:whizz>{item}</div>
{/each}
```

## 核心要点总结

- 动画在带键 each 块内容重新排序时触发，指令必须位于其直接子元素上。
- 动画支持参数；双花括号是表达式标签内的对象字面量。
- 自定义动画函数接收 `node`、`from/to` DOMRect 和参数，可返回 `css` 或 `tick`。
- `css` 优先于 `tick`，因为 Web 动画可脱离主线程，减少卡顿。

---

# <a id="doc-03-template-syntax-17-style"></a> style:（样式指令）

`style:` 指令为在元素上设置多个样式提供了简写形式。

```svelte

<div style:color="red">...</div>
<div style="color: red;">...</div>
```

值可以包含任意表达式：

```svelte
<div style:color={myColor}>...</div>
```

允许简写形式：

```svelte
<div style:color>...</div>
```

可以在单个元素上设置多个样式：

```svelte
<div style:color style:width="12rem" style:background-color={darkMode ? 'black' : 'white'}>...</div>
```

|                         |                  |
| ----------------------- | ---------------- |
| 要把样式标记为 important，使用 \` | important\` 修饰符： |

```svelte
<div style:color|important="red">...</div>
```

当 `style:` 指令与 `style` 属性同时使用时，指令优先，即使属性带有 `!important`：

```svelte
<div style:color="red" style="color: blue">This will be red</div>
<div style:color="red" style="color: blue !important">This will still be red</div>
```

可以设置 CSS 自定义属性：

```svelte
<div style:--columns={columns}>...</div>
```

## 核心要点总结

- `style:属性名` 是设置元素样式的简写，支持任意表达式和同名简写。  
  |  |  |  
  | --- | --- |
- 可在同一元素设置多个样式，用 `|important` 标记优先级。
- `style:` 指令优先于 `style` 属性，包括 `!important` 声明。
- 支持 CSS 自定义属性，如 `style:--columns`。

---

# <a id="doc-03-template-syntax-18-class"></a>class（类名）

为元素设置类名有两种方式：`class` 属性和 `class:` 指令。

## 属性

原始值与其他属性一样处理：

```svelte
<div class={large ? 'large' : 'small'}>...</div>
```

> [!NOTE]  
> 出于历史原因，假值（如 `false` 和 `NaN`）会被字符串化（`class="false"`），但 `class={undefined}`（或 `null`）会导致该属性被完全省略。未来的 Svelte 版本中，所有假值都会导致 `class` 被省略。


### 对象与数组

自 Svelte 5.16 起，`class` 可以是对象或数组，并通过 [clsx](https://github.com/lukeed/clsx) 转换为字符串。

如果值是对象，真值对应的键会被加入：

```svelte
<script>
	let { cool } = $props();
</script>


<div class={{ cool, lame: !cool }}>...</div>
```

如果值是数组，真值会被合并：

```svelte

<div class={[faded && 'saturate-0 opacity-50', large && 'scale-200']}>...</div>
```

注意，无论使用数组还是对象形式，都可以用一个条件同时设置多个类名，这在使用 Tailwind 等工具时特别有用。

数组可以包含数组和对象，clsx 会将其展平。这对把局部类名与属性组合起来很有用，例如：

```svelte

<script>
	let props = $props();
</script>

<button {...props} class={['cool-button', props.class]}>
	{@render props.children?.()}
</button>
```

该组件的使用者同样可以灵活混用对象、数组和字符串：

```svelte

<script>
	import Button from './Button.svelte';
	let useTailwind = $state(false);
</script>

<Button
	onclick={() => useTailwind = true}
	class={{ 'bg-blue-700 sm:w-1/2': useTailwind }}
>
	Accept the inevitability of Tailwind
</Button>
```

自 Svelte 5.19 起，Svelte 还暴露了 `ClassValue` 类型，即元素 `class` 属性接受的值类型。如果你想在组件属性中使用类型安全的类名，这很有用：

```svelte
<script lang="ts">
	import type { ClassValue } from 'svelte/elements';

	const props: { class: ClassValue } = $props();
</script>

<div class={['original', props.class]}>...</div>
```

## `class:` 指令

在 Svelte 5.16 之前，`class:` 指令是为元素条件设置类名最便捷的方式。

```svelte

<div class={{ cool, lame: !cool }}>...</div>
<div class:cool={cool} class:lame={!cool}>...</div>
```

与其他指令一样，类名与值同名时可以使用简写：

```svelte
<div class:cool class:lame={!cool}>...</div>
```

> [!NOTE] 除非你使用的是旧版 Svelte，否则建议避免使用 `class:`，因为 `class` 属性更强大、更易于组合。

## 核心要点总结

- 设置类名有两种方式：`class` 属性与 `class:` 指令。
- 自 5.16 起 `class` 支持对象和数组，由 clsx 转换；可展平嵌套结构、组合属性类名。
- 自 5.19 起可用 `ClassValue` 类型标注组件属性。
- 假值在历史版本中会被字符串化，未来版本将统一省略。
- 新版推荐使用 `class` 属性而非 `class:` 指令。

---

# <a id="doc-03-template-syntax-19-await-expressions"></a>await（await 表达式）

自 Svelte 5.36 起，可以在组件的三个此前不允许的位置使用 `await` 关键字：

- 组件 `<script>` 的顶层
- `$derived(...)` 声明内部
- 标记内部

此功能目前处于实验阶段，必须在[配置](/docs/kit/configuration) Svelte 的地方（通常是 `svelte.config.js`）添加 `experimental.async` 选项来启用：

```js
/// file: svelte.config.js
export default {
	compilerOptions: {
		experimental: {
			async: true
		}
	}
};
```

该实验性标志会在 Svelte 6 中移除。

## 同步更新

当 `await` 表达式依赖某块状态时，该状态的变化要等异步工作完成后才会反映到 UI 上，以避免 UI 处于不一致状态。换句话说，在这样的例子中……

```svelte

<script>
	let a = $state(1);
	let b = $state(2);

	async function add(a, b) {
		await new Promise((f) => setTimeout(f, 500)); // artificial delay
		return a + b;
	}
</script>

<input type="number" bind:value={a}>
<input type="number" bind:value={b}>

<p>{a} + {b} = {await add(a, b)}</p>
```

……如果增加 `a`，`<p>` 的内容*不会*立即变成这样——

```html
<p>2 + 2 = 3</p>
```

——而是在 `add(a, b)` 兑现后，文本才更新为 `2 + 2 = 4`。

更新可以重叠——较快的更新会在较早的较慢更新仍在进行时就反映到 UI 上。

## 并发

Svelte 会尽可能并行执行异步工作。例如，如果标记中有两个 `await` 表达式……

```svelte
<p>{await one(x)}</p>
<p>{await two(y)}</p>
```

……两个函数会同时运行，因为它们是独立的表达式，即使它们*视觉上*是顺序排列的。

这不适用于 `<script>` 内或异步函数内的顺序 `await` 表达式——它们像其他异步 JavaScript 一样运行。例外是独立的 `$derived` 表达式会独立更新，尽管它们首次创建时是顺序运行的：

```js
/** @param {number} x */
async function one(x) { return x; }
/** @param {number} y */
async function two(y) { return y; }
let x = $state(1);
let y = $state(2);
// ---cut---
// `b` will not be created until `a` has resolved,
// but once created they will update independently
// even if `x` and `y` update simultaneously
let a = $derived(await one(x));
let b = $derived(await two(y));
```

> [!NOTE] 如果写出这样的代码，Svelte 可能会给出 [`await_waterfall`](runtime-warnings#Client-warnings-await_waterfall) 警告

## 显示加载状态

要渲染占位 UI，可以把内容包裹在带有 [`pending`](svelte-boundary#Properties-pending) 代码片段的 `<svelte:boundary>` 中。它会在边界首次创建时显示，但后续更新不会显示，因为更新是全局协调的。

边界内容首次兑现并替换 `pending` 代码片段后，可以用 [`$effect.pending()`](\$effect#\$effect.pending) 检测后续的异步工作。例如，可用它在表单字段旁显示"正在异步验证你的输入"的加载提示。

也可以用 [`settled()`](svelte#settled) 得到一个在当前更新完成时兑现的 Promise：

```js
let color = 'red';
let answer = -1;
let updating = false;
// ---cut---
import { tick, settled } from 'svelte';

async function onclick() {
	updating = true;

	// without this, the change to `updating` will be
	// grouped with the other changes, meaning it
	// won't be reflected in the UI
	await tick();

	color = 'octarine';
	answer = 42;

	await settled();

	// any updates affected by `color` or `answer`
	// have now been applied
	updating = false;
}
```

## 错误处理

`await` 表达式中的错误会冒泡到最近的[错误边界](svelte-boundary)。

## 服务端渲染

Svelte 通过 `render(...)` API 支持异步服务端渲染（SSR）。使用时只需 await 其返回值：

```js
/// file: server.js
import { render } from 'svelte/server';
import App from './App.svelte';

const { head, body } = +++await+++ render(App);
```

> [!NOTE] 如果使用 SvelteKit 这样的框架，这一步会替你完成。

如果 SSR 期间遇到带 `pending` 代码片段的 `<svelte:boundary>`，会渲染该代码片段而忽略其余内容。在带 `pending` 代码片段的边界之外遇到的所有 `await` 表达式，都会在 `await render(...)` 返回前兑现并渲染其内容。

> [!NOTE] 未来我们计划加入流式实现，在后台渲染内容。


## 分叉

5.42 版本加入的 [`fork(...)`](svelte#fork) API 让你可以运行*预期*近期会发生的 `await` 表达式。这主要面向 SvelteKit 之类的框架实现预加载（例如用户表达导航意图时）。

```svelte
<script>
	import { fork } from 'svelte';
	import Menu from './Menu.svelte';

	let open = $state(false);

	/** @type {import('svelte').Fork | null} */
	let pending = null;

	function preload() {
		pending ??= fork(() => {
			open = true;
		});
	}

	function discard() {
		pending?.discard();
		pending = null;
	}
</script>

<button
	onfocusin={preload}
	onfocusout={discard}
	onpointerenter={preload}
	onpointerleave={discard}
	onclick={() => {
		pending?.commit();
		pending = null;

		// in case `pending` didn't exist
		// (if it did, this is a no-op)
		open = true;
	}}
>open menu</button>

{#if open}
	
	<Menu onclose={() => open = false} />
{/if}
```

## 注意事项

作为实验性功能，`await` 的处理细节（及 `$effect.pending()` 等相关 API）可能在非主版本发布中发生破坏性变更，不过我们会尽量把这些变更降到最低。

## 破坏性变更

当 `experimental.async` 选项为 `true` 时，副作用的运行顺序略有不同。具体来说，像 `{#if ...}` 和 `{#each ...}` 这样的*块*副作用现在会在同一组件中的 `$effect.pre` 或 `beforeUpdate` 之前运行，这意味着在[极少数情况](/playground/untitled?#H4sIAAAAAAAAE22R3VLDIBCFX2WLvUhnTHsf0zre-Q7WmfwtFV2BgU1rJ5N3F0jaOuoVcPbw7VkYhK4_URTiGYkMnIyjDjLsFGO3EvdCKkIvipdB8NlGXxSCPt96snbtj0gctab2-J_eGs2oOWBE6VunLO_2es-EDKZ5x5ZhC0vPNWM2gHXGouNzAex6hHH1cPHil_Lsb95YT9VQX6KUAbS2DrNsBdsdDFHe8_XSYjH1SrhELTe3MLpsemajweiWVPuxHSbKNd-8eQTdE0EBf4OOaSg2hwNhhE_ABB_ulJzjj9FULvIcqgm5vnAqUB7wWFMfhuugQWkcAr8hVD-mq8D12kOep24J_IszToOXdveGDsuNnZwbJUNlXsKnhJdhUcTo42s41YpOSneikDV5HL8BktM6yRcCAAA=)下，可能会更新一个本不应存在的块——但前提是你会在副作用中更新状态，而[这是应当避免的](\$effect#When-not-to-use-\$effect)。

## 核心要点总结

- Svelte 5.36+ 允许在 `<script>` 顶层、`$derived(...)` 和标记中使用 `await`，需启用 `experimental.async`（Svelte 6 将移除该标志）。
- 同步更新：依赖状态变化时 UI 等到异步完成才更新，避免不一致；更新可重叠。
- 标记中独立的 `await` 表达式并行执行；`<script>` 内仍顺序执行；`$derived` 创建后独立更新。
- `<svelte:boundary>` 的 `pending` 片段显示首次加载状态；`$effect.pending()` 与 `settled()` 检测后续异步工作。
- 错误冒泡到最近的错误边界；SSR 用 `await render(...)`，带 `pending` 的边界只渲染片段。
- `fork(...)`（5.42+）支持预加载；该功能实验性，可能发生破坏性变更。

---

# <a id="doc-03-template-syntax-index"></a>模板语法（Template syntax）

本部分是 Svelte 模板语法的参考文档，覆盖标记、控制流块、特殊标签和元素指令。

## 核心要点总结

- 基础标记：标签、属性、事件、文本表达式与注释。
- 控制流块：`{#if}`、`{#each}`、`{#await}`、`{#key}`。
- 代码片段：`{#snippet}` 与 `{@render}`。
- 特殊标签：`{@html}`、`{@const}`、`{@debug}`、`{let/const}`。
- 元素指令：`bind:`、`use:`、`transition:`、`in:`/`out:`、`animate:`、`style:`、`class:`。
- await 表达式：组件中直接使用 `await` 与同步更新。

---

# <a id="doc-04-styling-01-scoped-styles"></a>作用域样式（Scoped styles）

Svelte 组件可以包含 `<style>` 元素，其中含有属于该组件的 CSS。这些 CSS 默认是*作用域化*的，意味着样式不会应用到所讨论组件之外的页面元素上。

其实现方式是为受影响的元素添加一个类，该类基于组件样式的哈希值（例如 `svelte-123xyz`）。

```svelte
<style>
	p {
		/* this will only affect <p> elements in this component */
		color: burlywood;
	}
</style>
```

## 优先级

每个作用域选择器都会因作用域类（如 `.svelte-123xyz`）的加入而获得 [0-1-0 的优先级](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)提升。这意味着（例如）组件内定义的 `p` 选择器会优先于全局样式表中定义的 `p` 选择器，即使全局样式表后加载也是如此。

某些情况下，作用域类需要多次添加到选择器上，但第一次之后会以 `:where(.svelte-xyz123)` 的形式添加，以免进一步提高优先级。

## 作用域关键帧

如果组件定义了 `@keyframes`，其名称会使用相同的哈希方式限定在组件作用域内。组件中的任何 `animation` 规则也会相应调整：

```svelte
<style>
	.bouncy {
		animation: bounce 10s;
	}

	/* these keyframes are only accessible inside this component */
	@keyframes bounce {
		/* ... */
	}
</style>
```

## 核心要点总结

- Svelte 的 `<style>` 默认作用域化，通过基于样式哈希的类名（如 `svelte-123xyz`）实现。
- 作用域类使选择器优先级提升 0-1-0，组件内样式优先于全局样式。
- 重复添加的作用域类用 `:where(...)` 包裹以避免进一步提高优先级。
- `@keyframes` 名称也被作用域化，组件内的 `animation` 规则会自动调整引用。

---

# <a id="doc-04-styling-02-global-styles"></a>全局样式（Global styles）

## :global(...)

要对单个选择器全局应用样式，使用 `:global(...)` 修饰符：

```svelte
<style>
	:global(body) {
		/* applies to <body> */
		margin: 0;
	}

	div :global(strong) {
		/* applies to all <strong> elements, in any component,
		   that are inside <div> elements belonging
		   to this component */
		color: goldenrod;
	}

	p:global(.big.red) {
		/* applies to all <p> elements belonging to this component
		   with `class="big red"`, even if it is applied
		   programmatically (for example by a library) */
	}
</style>
```

如果要创建可全局访问的关键帧，需要在关键帧名称前加 `-global-`。

`-global-` 部分在编译时会被移除，之后代码中其他地方只需用 `my-animation-name` 引用该关键帧。

```svelte
<style>
	@keyframes -global-my-animation-name {
		/* code goes here */
	}
</style>
```

## :global

要对一组选择器全局应用样式，创建一个 `:global {...}` 块：

```svelte
<style>
	:global {
		/* applies to every <div> in your application */
		div { ... }

		/* applies to every <p> in your application */
		p { ... }
	}

	.a :global {
		/* applies to every `.b .c .d` element, in any component,
		   that is inside an `.a` element in this component */
		.b .c .d {...}
	}
</style>
```

> [!NOTE] 上面第二个例子也可以写成等价的 `.a :global .b .c .d` 选择器，其中 `:global` 之后的所有内容都不限定作用域，不过更推荐嵌套形式。

## 核心要点总结

- `:global(...)` 让单个选择器全局生效，可与局部选择器组合使用。
- 全局关键帧需以 `-global-` 为名称前缀，编译时移除该前缀。
- `:global {...}` 块让一组选择器全局生效，嵌套形式优于 `:global` 后接长选择器链。

---

# <a id="doc-04-styling-03-custom-properties"></a>自定义属性（Custom properties）

可以向组件传递 CSS 自定义属性——静态和动态的都可以：

```svelte
<Slider
	bind:value
	min={0}
	max={100}
	--track-color="black"
	--thumb-color="rgb({r} {g} {b})"
/>
```

> [!NOTE] 自定义属性必须逐个指定——不能通过[展开属性](basic-markup#Spread-attributes)传递。

在组件内部，可以用 [`var(...)`](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) 读取这些自定义属性（并提供回退值）：

```svelte
<style>
	.track {
		background: var(--track-color, #aaa);
	}

	.thumb {
		background: var(--thumb-color, blue);
	}
</style>
```

你并不*必须*直接在组件上指定这些值；只要自定义属性定义在父元素上，组件就可以使用它们。常见做法是在全局样式表的 `:root` 元素上定义自定义属性，使其应用于整个应用。

## 工作原理

上面的代码本质上脱糖为：

```svelte
<svelte-css-wrapper style="display: contents; --track-color: black; --thumb-color: rgb({r} {g} {b})">
	<Slider
		bind:value
		min={0}
		max={100}
	/>
</svelte-css-wrapper>
```

对于 SVG 元素，则使用 `<g>`：

```svelte
<g style="--track-color: black; --thumb-color: rgb({r} {g} {b})">
	<Slider
		bind:value
		min={0}
		max={100}
	/>
</g>
```

> [!NOTE] 虽然额外的元素不会影响布局，但它*会*影响某些 CSS 选择器，例如使用 `>` 组合器直接选中组件容器内元素的场景。

## 核心要点总结

- 可向组件传递静态或动态 CSS 自定义属性，但必须逐个指定，不能通过展开属性传递。
- 组件内用 `var(--name, fallback)` 读取，也可从父元素或 `:root` 继承。
- 编译时组件会被包裹进 `svelte-css-wrapper`（SVG 用 `<g>`）以承载自定义属性。
- 包裹元素不影响布局，但会影响 `>` 等直接子元素选择器。

---

# <a id="doc-04-styling-04-nested-style-elements"></a>嵌套的 <style> 元素（Nested <style> elements）

每个组件只能有一个顶层 `<style>` 标签。

不过，可以把 `<style>` 标签嵌套在其他元素或逻辑块内部。

这种情况下，`<style>` 标签会原样插入 DOM，不会对其进行作用域化处理。

```svelte
<div>
	<style>
		/* this style tag will be inserted as-is */
		div {
			/* this will apply to all `<div>` elements in the DOM */
			color: red;
		}
	</style>
</div>
```

## 核心要点总结

- 每个组件只允许一个顶层 `<style>` 标签。
- 嵌套在其他元素或逻辑块内的 `<style>` 会原样插入 DOM，不经过作用域化处理。

---

# <a id="doc-04-styling-index"></a>样式（Styling）

本部分介绍 Svelte 中 CSS 的作用域规则与全局样式写法。

## 核心要点总结

- 作用域样式：默认按组件哈希限定 CSS 作用域，并影响选择器优先级。
- 全局样式：用 `:global(...)` 和 `:global {...}` 声明全局规则与关键帧。
- 自定义属性：向组件传递 CSS 变量及其编译后的包裹机制。
- 嵌套 `<style>`：原样插入 DOM，不做作用域处理。

---

# <a id="doc-05-special-elements-01-svelte-boundary"></a><svelte:boundary>（边界）

```svelte
<svelte:boundary onerror={handler}>...</svelte:boundary>
```

> [!NOTE]  
> 此特性在 5.3.0 版本中加入。

边界（boundary）让你可以"隔离"应用的某些部分，从而：

- 提供 [`await`](await-expressions) 表达式首次兑现时应显示的 UI
- 处理渲染期间或运行副作用时发生的错误，并提供出错时应渲染的 UI

如果边界处理了错误（通过 `failed` 代码片段或 `onerror` 处理器，或两者都用），其原有内容会被移除。

> [!NOTE] 渲染过程之外发生的错误（例如在事件处理器中、`setTimeout` 之后或异步工作中）*不会*被错误边界捕获。

## 属性

要让边界起作用，必须提供以下一项或多项。


### `pending`

该代码片段会在边界首次创建时显示，并保持可见直到边界内所有 [`await`](await-expressions) 表达式都兑现（[演示](/playground/untitled#H4sIAAAAAAAAE21QQW6DQAz8ytY9BKQVpFdKkPqDHnorPWzAaSwt3tWugUaIv1eE0KpKD5as8YxnNBOw6RAKKOOAVrA4up5bEy6VGknOyiO3xJ8qMnmPAhpOZDFC8T6BXPyiXADQ258X77P1FWg4moj_4Y1jQZZ49W0CealqruXUcyPkWLVozQXbZDC2R606spYiNo7bqA7qab_fp2paFLUElD6wYhzVa3AdRUySgNHZAVN1qDZaLRHljTp0vSTJ9XJjrSbpX5f0eZXN6zLXXOa_QfmurIVU-moyoyH5ib87o7XuYZfOZe6vnGWmx1uZW7lJOq9upa-sMwuUZdkmmfIbfQ1xZwwaBL8ECgk9zh8axJAdiVsoTsZGnL8Bg4tX_OMBAAA=)）：

```svelte
<svelte:boundary>
	<p>{await delayed('hello!')}</p>

	{#snippet pending()}
		<p>loading...</p>
	{/snippet}
</svelte:boundary>
```

`pending` 代码片段在后续异步更新时*不会*显示——对此可以使用 [`$effect.pending()`](\$effect#\$effect.pending)。

> [!NOTE] 服务端渲染期间，带 `pending` 代码片段的边界只渲染该片段并忽略其余内容。见[服务端渲染](await-expressions#Server-side-rendering)。


### `failed`

如果提供了 `failed` 代码片段，当边界内抛出错误时会渲染它，并传入 `error` 和一个重建内容的 `reset` 函数（[演示](/playground/hello-world#H4sIAAAAAAAAE3VRy26DMBD8lS2tFCIh6JkAUlWp39Cq9EBg06CAbdlLArL87zWGKk8ORnhmd3ZnrD1WtOjFXqKO2BDGW96xqpBD5gXerm5QefG39mgQY9EIWHxueRMinLosti0UPsJLzggZKTeilLWgLGc51a3gkuCjKQ7DO7cXZotgJ3kLqzC6hmex1SZnSXTWYHcrj8LJjWTk0PHoZ8VqIdCOKayPykcpuQxAokJaG1dGybYj4gw4K5u6PKTasSbjXKgnIDlA8VvUdo-pzonraBY2bsH7HAl78mKSHZpgIcuHjq9jXSpZSLixRlveKYQUXhQVhL6GPobXAAb7BbNeyvNUs4qfRg3OnELLj5hqH9eQZqCnoBwR9lYcQxuVXeBzc8kMF8yXY4yNJ5oGiUzP_aaf_waTRGJib5_Ad3P_vbCuaYxzeNpbU0eUMPAOKh7Yw1YErgtoXyuYlPLzc10_xo_5A91zkQL_AgAA))：

```svelte
<svelte:boundary>
	<FlakyComponent />

	{#snippet failed(error, reset)}
		<button onclick={reset}>oops! try again</button>
	{/snippet}
</svelte:boundary>
```

> [!NOTE]  
> 和[传给组件的代码片段](snippet#Passing-snippets-to-components)一样，`failed` 代码片段可以显式作为属性传入……
>
> ```svelte
> <svelte:boundary {failed}>...</svelte:boundary>
> ```
>
> ……也可以像上面的例子那样，直接在边界内部声明（隐式传入）。

### `onerror`

如果提供了 `onerror` 函数，它会收到同样的 `error` 和 `reset` 两个参数。这对用错误上报服务追踪错误很有用……

```svelte
<svelte:boundary onerror={(e) => report(e)}>
	...
</svelte:boundary>
```

……或者在边界之外使用 `error` 和 `reset`：

```svelte
<script>
	let error = $state(null);
	let reset = $state(() => {});

	function onerror(e, r) {
		error = e;
		reset = r;
	}
</script>

<svelte:boundary {onerror}>
	<FlakyComponent />
</svelte:boundary>

{#if error}
	<button onclick={() => {
		error = null;
		reset();
	}}>
		oops! try again
	</button>
{/if}
```

如果 `onerror` 函数内部发生错误（或你重新抛出错误），会由父边界处理（如果存在）。


## 使用 `transformError`

默认情况下，错误边界在服务端不起作用——如果渲染期间发生错误，整个渲染都会失败。

自 5.51 起，对于带 `failed` 代码片段的边界，可以通过给 [`render(...)`](imperative-component-api#render) 传入 `transformError` 函数来控制这一行为。

> [!NOTE] 如果你通过 SvelteKit 之类的框架使用 Svelte，很可能无法直接访问 `render(...)` 调用——框架必须替你配置 `transformError`。SvelteKit 不久将通过 [`handleError`](../kit/hooks#handleError) 钩子添加对此的支持。

`transformError` 函数必须返回一个可 JSON 序列化的对象，用于渲染 `failed` 代码片段。该对象会被序列化，并在浏览器中用于水合该片段：

```js
// @errors: 1005
import { render } from 'svelte/server';
import App from './App.svelte';

const { head, body } = await render(App, {
	transformError: (error) => {
		// log the original error, with the stack trace...
		console.error(error);

		// ...and return a sanitized user-friendly error
		// to display in the `failed` snippet
		return {
			message: 'An error occurred!'
		};
	};
});
```

如果 `transformError` 抛出（或重新抛出）错误，整个 `render(...)` 会以该错误失败。

> [!NOTE] 服务端渲染期间的错误可能在 `message` 和 `stack` 中含有敏感信息。建议对这些信息做脱敏处理，而不是原样发送到浏览器。

如果边界有 `onerror` 处理器，水合时会用反序列化后的错误对象调用它。

[`mount`](imperative-component-api#mount) 和 [`hydrate`](imperative-component-api#hydrate) 函数也接受 `transformError` 选项，默认是恒等函数。和 `render` 一样，该函数在渲染时错误传给 `failed` 代码片段或 `onerror` 处理器之前对其进行转换。

## 核心要点总结

- `<svelte:boundary>`（5.3+）隔离应用部分，提供 `pending` 加载 UI 和 `failed`/`onerror` 错误处理。
- 边界处理错误后会移除原有内容；渲染过程外的错误不被捕获。
- 代码片段可显式传入或在边界内隐式声明；`onerror` 可在边界外管理错误状态。
- 5.51+ 支持 `transformError` 处理服务端错误，返回可序列化对象用于水合，建议脱敏。
- `mount`/`hydrate` 也支持 `transformError`，默认恒等函数。

---

# <a id="doc-05-special-elements-02-svelte-window"></a><svelte:window>（窗口）

```svelte
<svelte:window onevent={handler} />
```

```svelte
<svelte:window bind:prop={value} />
```

`<svelte:window>` 元素让你向 `window` 对象添加事件监听器，而不必担心组件销毁时移除它们，也不必在服务端渲染时检查 `window` 是否存在。

该元素只能出现在组件顶层——不能位于块或元素内部。

```svelte
<script>
	function handleKeydown(event) {
		alert(`pressed the ${event.key} key`);
	}
</script>

<svelte:window onkeydown={handleKeydown} />
```

还可以绑定到以下属性：

- `innerWidth`
- `innerHeight`
- `outerWidth`
- `outerHeight`
- `scrollX`
- `scrollY`
- `online` —— `window.navigator.onLine` 的别名
- `devicePixelRatio`

除 `scrollX` 和 `scrollY` 外都是只读的。

```svelte
<svelte:window bind:scrollY={y} />
```

> [!NOTE] 注意，为避免无障碍访问问题，页面不会滚动到初始值。只有 `scrollX` 和 `scrollY` 绑定变量的后续变化才会引发滚动。如果你确实有理由在组件渲染时滚动，请在 `$effect` 中调用 `scrollTo()`。

## 核心要点总结

- `<svelte:window>` 在组件顶层为 `window` 添加事件监听器，自动清理且 SSR 安全。
- 可绑定 `innerWidth`、`innerHeight`、`scrollX`、`scrollY`、`online` 等属性，除滚动位置外均只读。
- 初始值不会触发滚动，需要初始滚动时在 `$effect` 中调用 `scrollTo()`。

---

# <a id="doc-05-special-elements-03-svelte-document"></a><svelte:document>（文档）

```svelte
<svelte:document onevent={handler} />
```

```svelte
<svelte:document bind:prop={value} />
```

与 `<svelte:window>` 类似，该元素让你为 `document` 上的事件（如不会在 `window` 上触发的 `visibilitychange`）添加监听器。它还允许在 `document` 上使用[附加](@attach)。

和 `<svelte:window>` 一样，该元素只能出现在组件顶层，绝不能位于块或元素内部。

```svelte
<svelte:document onvisibilitychange={handleVisibilityChange} {@attach someAttachment} />
```

还可以绑定到以下属性：

- `activeElement`
- `fullscreenElement`
- `pointerLockElement`
- `visibilityState`

全部都是只读的。

## 核心要点总结

- `<svelte:document>` 在组件顶层监听 `document` 事件（如 `visibilitychange`），且支持附加。
- 可绑定 `activeElement`、`fullscreenElement`、`pointerLockElement`、`visibilityState`，全部只读。
- 与 `<svelte:window>` 一样，必须位于组件顶层，不可嵌套在块或元素内。

---

# <a id="doc-05-special-elements-04-svelte-body"></a><svelte:body>（主体）

```svelte
<svelte:body onevent={handler} />
```

与 `<svelte:window>` 类似，该元素让你为 `document.body` 上的事件（如不会在 `window` 上触发的 `mouseenter` 和 `mouseleave`）添加监听器。它还允许在 `<body>` 元素上使用[动作](use)。

和 `<svelte:window>`、`<svelte:document>` 一样，该元素只能出现在组件顶层，绝不能位于块或元素内部。

```svelte
<svelte:body onmouseenter={handleMouseenter} onmouseleave={handleMouseleave} use:someAction />
```

## 核心要点总结

- `<svelte:body>` 在组件顶层监听 `document.body` 事件（如 `mouseenter`/`mouseleave`），支持动作。
- 与 `<svelte:window>`、`<svelte:document>` 一样，必须位于组件顶层。

---

# <a id="doc-05-special-elements-05-svelte-head"></a><svelte:head>（头部）

```svelte
<svelte:head>...</svelte:head>
```

该元素可以把元素插入 `document.head`。服务端渲染期间，`head` 内容会与主体 `body` 内容分开暴露。

和 `<svelte:window>`、`<svelte:document>`、`<svelte:body>` 一样，该元素只能出现在组件顶层，绝不能位于块或元素内部。

```svelte
<svelte:head>
	<title>Hello world!</title>
	<meta name="description" content="This is where the description goes for SEO" />
</svelte:head>
```

## 核心要点总结

- `<svelte:head>` 把内容插入 `document.head`，SSR 时与 `body` 分开输出。
- 与其他宿主元素一样，必须位于组件顶层，不可嵌套。
- 常用于设置 `<title>` 和 SEO 相关的 `<meta>` 标签。

---

# <a id="doc-05-special-elements-06-svelte-element"></a> <svelte:element>（动态元素）

```svelte
<svelte:element this={expression} />
```

`<svelte:element>` 元素让你渲染编写时未知的元素，例如来自 CMS 的元素。存在的任何属性和事件监听器都会应用到该元素上。

唯一支持的绑定是 `bind:this`，因为 Svelte 的内置绑定不适用于通用元素。

如果 `this` 的值是空值（nullish），该元素及其子元素都不会渲染。

如果 `this` 是[空元素](https://developer.mozilla.org/en-US/docs/Glossary/Void_element)（如 `br`）的名称，而 `<svelte:element>` 有子元素，开发模式下会抛出运行时错误：

```svelte
<script>
	let tag = $state('hr');
</script>

<svelte:element this={tag}>
	This text cannot appear inside an hr element
</svelte:element>
```

Svelte 从元素周围环境推断命名空间，而不是从 `this` 的值推断（`'svg'` 本身除外）。如果 SVG 元素不在普通 `<svg>` 元素或另一个已知 SVG 命名空间的元素内，必须用 `xmlns` 属性指定命名空间：

```svelte
<svelte:element this={tag} xmlns="http://www.w3.org/2000/svg" />
```

这也适用于 `this` 值为 `'svg'` 的 `<svelte:element>` 的 SVG 子元素。在父元素上设置 `xmlns`，让子元素继承 SVG 命名空间：

```svelte
<svelte:element this={tag} xmlns="http://www.w3.org/2000/svg">
	<svelte:element this={childTag} />
</svelte:element>
```

如果没有正确的命名空间，SVG 元素可能在服务端渲染后显示，但在客户端重建时消失。

`this` 必须是合法的 DOM 元素标签名，`#text` 或 `svelte:head` 之类的值不起作用。

## 核心要点总结

- `<svelte:element this={tag}>` 渲染编写时未知的元素，属性和事件监听器会照常应用。
- 仅支持 `bind:this` 绑定；`this` 为空值时不渲染元素及其子元素。
- 空元素带子元素会在开发模式抛错。
- 命名空间从上下文推断，SVG 脱离 `<svg>` 时需显式 `xmlns`，否则客户端重建时可能消失。
- `this` 必须是合法 DOM 标签名。

---

# <a id="doc-05-special-elements-07-svelte-options"></a> <svelte:options>（组件选项）

```svelte
<svelte:options option={value} />
```

`<svelte:options>` 元素用于指定每个组件的编译器选项，详见[编译器部分](svelte-compiler#compile)。可用的选项有：

- `runes={true}` —— 强制组件进入*符文模式*（见[旧版 API](legacy-overview)部分）
- `runes={false}` —— 强制组件进入*旧版模式*
- `namespace="..."` —— 该组件使用的命名空间，可为 "html"（默认）、"svg" 或 "mathml"
- `customElement={...}` —— 把该组件编译为自定义元素时使用的[选项](custom-elements#Component-options)。若传入字符串，会作为 `tag` 选项
- `css="injected"` —— 组件会内联注入样式：服务端渲染时作为 `<style>` 标签注入 `head`，客户端渲染时通过 JavaScript 加载
- `customRenderer="..."` —— 提供该组件渲染所用[自定义渲染器](custom-renderers)的模块。用 `customRenderer={null}` 表示用 DOM 而非默认渲染器渲染。需要 `experimental.customRenderer` 编译器选项

> [!LEGACY] 已弃用的选项  
> Svelte 4 还包含以下选项。它们在 Svelte 5 中已弃用，且在符文模式下无效。
>
> - `immutable={true}` —— 你从不使用可变数据，因此编译器可以做简单的引用相等检查来判断值是否变化
> - `immutable={false}` —— 默认值。Svelte 对可变对象是否变化会更保守
> - `accessors={true}` —— 为组件属性添加 getter 和 setter
> - `accessors={false}` —— 默认值

```svelte
<svelte:options customElement="my-custom-element" />
```

## 核心要点总结

- `<svelte:options>` 设置组件级编译器选项。
- 可强制符文模式/旧版模式、指定命名空间、配置自定义元素与自定义渲染器、内联注入 CSS。
- `customRenderer` 需要 `experimental.customRenderer` 选项，`null` 表示使用 DOM 渲染。
- Svelte 4 的 `immutable` 和 `accessors` 选项已弃用，符文模式下无效。

---

# <a id="doc-05-special-elements-index"></a>特殊元素（Special elements）

本部分介绍 Svelte 提供的内置特殊元素。

## 核心要点总结

- `<svelte:boundary>`：错误与异步边界，提供加载与失败 UI。
- `<svelte:window>` / `<svelte:document>` / `<svelte:body>`：在组件顶层监听宿主对象事件并绑定属性。
- `<svelte:head>`：向文档头部注入内容。
- `<svelte:element>`：渲染运行时才知道标签名的元素。
- `<svelte:options>`：设置组件级编译器选项。

---

# <a id="doc-06-runtime-01-stores"></a>Store（存储）

*store* 是一个通过简单的 *store 契约*实现对值响应式访问的对象。[`svelte/store` 模块](../svelte-store)包含满足该契约的最小 store 实现。

只要持有对 store 的引用，就可以在组件中通过给变量名加 `$` 前缀来访问它的值。这会让 Svelte 声明该带前缀的变量、在组件初始化时订阅 store，并在适当时机取消订阅。

对 `$` 前缀变量的赋值要求该变量是可写 store，并会调用该 store 的 `.set` 方法。

注意，store 必须在组件顶层声明——不能在 `if` 块或函数内部。

局部变量（不代表 store 值）*不得*带 `$` 前缀。

```svelte
<script>
	import { writable } from 'svelte/store';

	const count = writable(0);
	console.log($count); // logs 0

	count.set(1);
	console.log($count); // logs 1

	$count = 2;
	console.log($count); // logs 2
</script>
```

## 何时使用 store

在 Svelte 5 之前，store 是创建跨组件响应式状态或抽取逻辑的首选方案。有了符文后，这些用途大大减少：

- 抽取逻辑时，最好利用符文的通用响应性：可以在组件顶层之外使用符文，甚至可以放进 JavaScript 或 TypeScript 文件（使用 `.svelte.js` 或 `.svelte.ts` 后缀）
- 创建共享状态时，可以创建一个包含所需值的 `$state` 对象，然后操作该状态

```ts
/// file: state.svelte.js
export const userState = $state({
	name: 'name',
	/* ... */
});
```

```svelte

<script>
	import { userState } from './state.svelte.js';
</script>

<p>User name: {userState.name}</p>
<button onclick={() => {
	userState.name = 'new name';
}}>
	change name
</button>
```

当你有复杂的异步数据流，或者需要对值更新和变更监听进行更手动的控制时，store 仍然是很好的方案。如果你熟悉 RxJs 并想复用相关知识，`$` 前缀同样会让你得心应手。


## store 的粒度

store 会把整个值通知给订阅者。与深度响应的 [`$state` 代理](\$state#Deep-state)不同，store 中的普通对象不会追踪单个属性的读取。因此，读取 `$user.name` 的 [`$effect`](\$effect) 在 store 因其他属性（如 `age`）变化而更新时也会重新运行。

如果副作用只想对某个特定值作出响应，可用 [`$derived`](\$derived) 选出该值：

```svelte

<script>
	import { writable } from 'svelte/store';

	const user = writable({ name: 'Ada', age: 36 });
	let name = $derived($user.name);

	$effect(() => {
		// Re-runs when either name or age changes
		console.log('Store updated:', $user.name);
	});

	$effect(() => {
		// Re-runs only when name changes
		console.log('Name changed:', name);
	});
</script>

<button onclick={() => ($user.age += 1)}>Increase age</button>
<button onclick={() => ($user.name += '!')}>Change name</button>
```

## svelte/store

`svelte/store` 模块包含满足 store 契约的最小实现。它提供了创建可从外部更新的 store、只能从内部更新的 store，以及组合和派生 store 的方法。


### `writable`

创建一个值可以从组件"外部"设置的 store。它被创建为一个带有额外 `set` 和 `update` 方法的对象。

`set` 是接受一个参数（要设置的值）的方法。如果 store 值尚不等于该参数值，就会被设置为该值。

`update` 是接受一个回调作为参数的方法。回调接收当前 store 值作为参数，并返回要设置到 store 中的新值。

```js
/// file: store.js
import { writable } from 'svelte/store';

const count = writable(0);

count.subscribe((value) => {
	console.log(value);
}); // logs '0'

count.set(1); // logs '1'

count.update((n) => n + 1); // logs '2'
```

如果传入函数作为第二个参数，它会在订阅者数量从零变为一时被调用（但从一变为二时不会，以此类推）。该函数会收到一个 `set` 函数（改变 store 的值）和一个 `update` 函数（类似 store 的 `update` 方法，接受回调从旧值计算新值）。它必须返回一个 `stop` 函数，在订阅者数量从一变为零时调用。

```js
/// file: store.js
import { writable } from 'svelte/store';

const count = writable(0, () => {
	console.log('got a subscriber');
	return () => console.log('no more subscribers');
});

count.set(1); // does nothing

const unsubscribe = count.subscribe((value) => {
	console.log(value);
}); // logs 'got a subscriber', then '1'

unsubscribe(); // logs 'no more subscribers'
```

注意，`writable` 的值在被销毁时（例如页面刷新）会丢失。不过你可以自己编写逻辑把值同步到 `localStorage` 等地方。

### `readable`

创建一个值不能从"外部"设置的 store。第一个参数是 store 的初始值，`readable` 的第二个参数与 `writable` 的第二个参数相同。

```ts
import { readable } from 'svelte/store';

const time = readable(new Date(), (set) => {
	set(new Date());

	const interval = setInterval(() => {
		set(new Date());
	}, 1000);

	return () => clearInterval(interval);
});

const ticktock = readable('tick', (set, update) => {
	const interval = setInterval(() => {
		update((sound) => (sound === 'tick' ? 'tock' : 'tick'));
	}, 1000);

	return () => clearInterval(interval);
});
```


### `derived`

从一个或多个其他 store 派生出一个 store。回调在第一个订阅者订阅时首次运行，之后在依赖的 store 变化时运行。

最简单的形式中，`derived` 接受单个 store，回调返回派生值。

```ts
// @filename: ambient.d.ts
import { type Writable } from 'svelte/store';

declare global {
	const a: Writable<number>;
}

export {};

// @filename: index.ts
// ---cut---
import { derived } from 'svelte/store';

const doubled = derived(a, ($a) => $a * 2);
```

回调可以接受第二个参数 `set` 和可选的第三个参数 `update` 来异步设置值，并在适当时机调用其中之一或两者。

此时还可以传第三个参数给 `derived`——在 `set` 或 `update` 首次调用之前派生 store 的初始值。如果未指定初始值，store 的初始值为 `undefined`。

```ts
// @filename: ambient.d.ts
import { type Writable } from 'svelte/store';

declare global {
	const a: Writable<number>;
}

export {};

// @filename: index.ts
// @errors: 18046 2769 7006
// ---cut---
import { derived } from 'svelte/store';

const delayed = derived(
	a,
	($a, set) => {
		setTimeout(() => set($a), 1000);
	},
	2000
);

const delayedIncrement = derived(a, ($a, set, update) => {
	set($a);
	setTimeout(() => update((x) => x + 1), 1000);
	// every time $a produces a value, this produces two
	// values, $a immediately and then $a + 1 a second later
});
```

如果回调返回函数，它会在 a) 回调再次运行时，或 b) 最后一个订阅者取消订阅时被调用。

```ts
// @filename: ambient.d.ts
import { type Writable } from 'svelte/store';

declare global {
	const frequency: Writable<number>;
}

export {};

// @filename: index.ts
// ---cut---
import { derived } from 'svelte/store';

const tick = derived(
	frequency,
	($frequency, set) => {
		const interval = setInterval(() => {
			set(Date.now());
		}, 1000 / $frequency);

		return () => {
			clearInterval(interval);
		};
	},
	2000
);
```

在这两种情况下，都可以传一个参数数组作为第一个参数，而不是单个 store。

```ts
// @filename: ambient.d.ts
import { type Writable } from 'svelte/store';

declare global {
	const a: Writable<number>;
	const b: Writable<number>;
}

export {};

// @filename: index.ts

// ---cut---
import { derived } from 'svelte/store';

const summed = derived([a, b], ([$a, $b]) => $a + $b);

const delayed = derived([a, b], ([$a, $b], set) => {
	setTimeout(() => set($a + $b), 1000);
});
```

### `readonly`

这个简单的辅助函数让 store 变为只读。你仍然可以用这个新的只读 store 订阅原始 store 的变更。

```js
import { readonly, writable } from 'svelte/store';

const writableStore = writable(1);
const readableStore = readonly(writableStore);

readableStore.subscribe(console.log);

writableStore.set(2); // console: 2
// @errors: 2339
readableStore.set(2); // ERROR
```

### `get`

通常，应通过订阅 store 并使用随时间变化的值来读取它。偶尔可能需要获取未订阅 store 的值，`get` 可以做到这一点。

> [!NOTE] 其原理是创建订阅、读取值、然后取消订阅。因此不建议在高频代码路径中使用。

```ts
// @filename: ambient.d.ts
import { type Writable } from 'svelte/store';

declare global {
	const store: Writable<string>;
}

export {};

// @filename: index.ts
// ---cut---
import { get } from 'svelte/store';

const value = get(store);
```

## store 契约

```ts
// @noErrors
store = { subscribe: (subscription: (value: any) => void) => (() => void), set?: (value: any) => void }
```

你可以不依赖 [`svelte/store`](../svelte-store)，通过实现 *store 契约* 来创建自己的 store：

1. store 必须包含 `.subscribe` 方法，它必须接受一个订阅函数作为参数。调用 `.subscribe` 时，该订阅函数必须立即同步地以 store 当前值被调用。之后 store 值变化时，所有活跃的订阅函数都必须同步调用。
2. `.subscribe` 方法必须返回一个取消订阅函数。调用取消订阅函数必须停止该订阅，且对应的订阅函数不能再被 store 调用。
3. store 可以*可选*地包含 `.set` 方法，它必须接受 store 的新值作为参数，并同步调用所有活跃的订阅函数。这样的 store 称为*可写 store*。

为了与 RxJS Observable 互操作，`.subscribe` 也允许返回一个带 `.unsubscribe` 方法的对象，而不是直接返回取消订阅函数。但注意，除非 `.subscribe` 同步调用订阅函数（Observable 规范并不要求），否则 Svelte 会一直把 store 的值视为 `undefined`。

## 核心要点总结

- store 通过 `$` 前缀在组件中响应式访问，必须在组件顶层声明；赋值调用 `.set`。
- Svelte 5 推荐用符文处理共享状态与逻辑抽取；store 仍适合复杂异步流与手动控制。
- store 通知整个值，不追踪单个属性；用 `$derived` 选出需要响应的值。
- `svelte/store` 提供 `writable`、`readable`、`derived`、`readonly`、`get`。
- store 契约要求 `.subscribe` 同步通知并返回取消订阅函数，`.set` 可选。

---

# <a id="doc-06-runtime-02-context"></a> 上下文（Context）

上下文让组件可以访问由父组件持有的值，而不必把它们作为属性层层传递（可能需要穿过很多中间组件，即所谓的"属性钻取"）。

通过 `createContext` 创建一个 `[get, set, has]` 三元组函数，可以在父组件中设置上下文、在子组件中获取它：

```svelte

<script>
	import Parent from './Parent.svelte';
	import Child from './Child.svelte';
</script>

<Parent>
	<Child />
</Parent>
```

```svelte

<script>
	import { setUserContext } from './context';

	let { children } = $props();

	setUserContext({ name: 'world' });
</script>

{@render children()}
```

```svelte

<script>
	import { getUserContext } from './context';

	const user = getUserContext();
</script>

<h1>hello {user.name}, inside Child.svelte</h1>
```

```ts
/// file: context.ts
import { createContext } from 'svelte';

interface User {
	name: string;
}

export const [getUserContext, setUserContext] = createContext<User>();
```

> [!NOTE] `createContext` 在 5.40 版本中加入。如果使用更早的 Svelte 版本，必须改用 `setContext` 和 `getContext`。

当 `Parent.svelte` 并不直接知道 `Child.svelte`，而是如上所示把它作为 `children` [代码片段](snippet)的一部分渲染时，这种方式尤其有用。

## `setContext` 与 `getContext`

作为 `createContext` 的替代方案，可以直接使用 `setContext` 和 `getContext`。父组件用 `setContext(key, value)` 设置上下文……

```svelte

<script>
	import { setContext } from 'svelte';

	setContext('my-context', 'hello from Parent.svelte');
</script>
```

……子组件用 `getContext` 获取：

```svelte

<script>
	import { getContext } from 'svelte';

	const message = getContext('my-context');
</script>

<h1>{message}, inside Child.svelte</h1>
```

键（上例中的 `'my-context'`）和上下文本身都可以是任意 JavaScript 值。

> [!NOTE] 推荐用 `createContext`，因为它提供更好的类型安全，且无需使用键。

除了 [`setContext`](svelte#setContext) 和 [`getContext`](svelte#getContext)，Svelte 还暴露了 [`hasContext`](svelte#hasContext) 和 [`getAllContexts`](svelte#getAllContexts) 函数。


## 在上下文中使用状态

可以在上下文中存储响应式状态……

```svelte

<script>
	import { setCounter } from './context.ts';
	import Child from './Child.svelte';

	let counter = $state({
		count: 0
	});

	setCounter(counter);
</script>

<button onclick={() => counter.count += 1}>
	increment
</button>

<Child />
<Child />
<Child />

<button onclick={() => counter.count = 0}>
	reset
</button>
```

```svelte

<script>
	import { getCounter } from './context.ts';

	const counter = getCounter();
</script>

<p>{counter.count}</p>
```

```ts
/// file: context.ts
import { createContext } from 'svelte';

interface Counter {
	count: number;
}

export const [getCounter, setCounter] = createContext<Counter>();
```

……但注意，如果*重新赋值* `counter` 而不是更新它，就会"断链"——换句话说，不要这样写……

```svelte
<button onclick={() => counter = { count: 0 } }>
	reset
</button>
```

……而要这样写：

```svelte
<button onclick={() => +++counter.count = 0+++}>
	reset
</button>
```

写错时 Svelte 会给出警告。

类似地，要通过上下文传递原始值，请按 [Passing state into functions](\$state#Passing-state-into-functions) 中所述使用函数。


## 带上下文挂载组件

要用特定上下文挂载组件，可以创建一个包装组件，在渲染该组件前设置上下文。这对[组件测试](testing#Unit-and-component-tests-with-Vitest-Component-testing)或任何需要通过 `mount` 提供上下文的场景很有用。自 5.49 版本起，可以这样做：

```js
import { mount, unmount } from 'svelte';
import { expect, test } from 'vitest';
import { setUserContext } from './context';
import MyComponent from './MyComponent.svelte';

test('MyComponent', () => {
	function Wrapper(...args) {
		setUserContext({ name: 'Bob' });
		return MyComponent(...args);
	}

	const component = mount(Wrapper, {
		target: document.body
	});

	expect(document.body.innerHTML).toBe('<h1>Hello Bob!</h1>');

	unmount(component);
});
```

这种方法同样适用于 [`hydrate`](imperative-component-api#hydrate) 和 [`render`](imperative-component-api#render)。

包装组件设置的上下文只应用于那棵被挂载的组件树。每次调用 `mount`、`hydrate` 或 `render` 都会创建一个独立的包装实例，因此上下文不会泄漏到其他已挂载组件。

## 替代全局状态

当状态被许多不同组件共享时，你可能会想把它放进独立模块，在需要的地方直接导入：

```js
/// file: state.svelte.js
export const myGlobalState = $state({
	user: {
		// ...
	}
	// ...
});
```

很多情况下这完全没问题，但有风险：如果在服务端渲染期间修改了该状态（虽然不推荐，但完全可能！）……

```svelte

<script>
	import { myGlobalState } from './state.svelte.js';

	let { data } = $props();

	if (data.user) {
		myGlobalState.user = data.user;
	}
</script>
```

……这些数据就可能被*下一个*用户访问到。上下文解决了这个问题，因为它不在请求之间共享。

## 核心要点总结

- 上下文让子组件无需属性钻取即可访问父组件持有的值。
- `createContext`（5.40+）创建 get/set/has 三元组，类型安全且无需键；旧版用 `setContext`/`getContext`。
- 上下文可存响应式状态，但不能整体重新赋值，否则断链；写错会警告。
- 5.49+ 可用包装组件为 `mount`/`hydrate`/`render` 提供上下文，且上下文不跨调用泄漏。
- 上下文按请求隔离，避免全局状态在 SSR 时跨用户泄漏。

---

# <a id="doc-06-runtime-03-lifecycle-hooks"></a>生命周期钩子（Lifecycle hooks）

在 Svelte 5 中，组件生命周期只包含两部分：创建和销毁。中间的一切——某些状态何时更新——与整个组件无关；只有需要响应状态变化的部分才会收到通知。这是因为在底层，最小的变化单位其实不是组件，而是组件在初始化时建立的（渲染）副作用。因此，不存在"更新前"/"更新后"这样的钩子。

## `onMount`

`onMount` 函数调度一个回调，在组件挂载到 DOM 后立即运行。它必须在组件初始化期间调用（但不必*位于*组件内部；可以从外部模块调用）。

`onMount` 不会在服务端渲染的组件中运行。

```svelte
<script>
	import { onMount } from 'svelte';

	onMount(() => {
		console.log('the component has mounted');
	});
</script>
```

如果 `onMount` 返回函数，它会在组件卸载时被调用。

```svelte
<script>
	import { onMount } from 'svelte';

	onMount(() => {
		const interval = setInterval(() => {
			console.log('beep');
		}, 1000);

		return () => clearInterval(interval);
	});
</script>
```

> [!NOTE] 此行为仅在传给 `onMount` 的函数是*同步*的才生效。`async` 函数总是返回 `Promise`。

## `onDestroy`

调度一个回调，在组件卸载前立即运行。

在 `onMount`、`beforeUpdate`、`afterUpdate` 和 `onDestroy` 中，这是唯一一个会在服务端组件中运行的。

```svelte
<script>
	import { onDestroy } from 'svelte';

	onDestroy(() => {
		console.log('the component is being destroyed');
	});
</script>
```

当一个组件替换另一个组件时（例如在 [`{#key}`](key) 块内，或 `<Thing />` 中 `Thing` 的值变化时），新组件会在旧组件销毁之前创建。因此新组件的 `<script>` 会在旧组件的 `onDestroy` 回调之前运行。这些回调在新组件的 `onMount` 回调之前运行，除非旧组件播放移出[过渡](transition)，此时它们会在过渡结束时运行。

## `tick`

虽然没有"更新后"钩子，但可以用 `tick` 确保在继续之前 UI 已更新。`tick` 返回一个 Promise，待所有待定的状态变更应用后兑现；如果没有待定变更，则在下一个微任务中兑现。

```svelte
<script>
	import { tick } from 'svelte';

	$effect.pre(() => {
		console.log('the component is about to update');
		tick().then(() => {
				console.log('the component just updated');
		});
	});
</script>
```

## 已弃用：`beforeUpdate` / `afterUpdate`

Svelte 4 包含在组件整体更新前后运行的钩子。为向后兼容，这些钩子在 Svelte 5 中做了兼容层处理，但在使用符文的组件中不可用。

```svelte
<script>
	import { beforeUpdate, afterUpdate } from 'svelte';

	beforeUpdate(() => {
		console.log('the component is about to update');
	});

	afterUpdate(() => {
		console.log('the component just updated');
	});
</script>
```

应使用 `$effect.pre` 代替 `beforeUpdate`，用 `$effect` 代替 `afterUpdate`——这些符文提供更细粒度的控制，只对真正关心的变化作出响应。


### 聊天窗口示例

要实现一个聊天窗口：新消息出现时自动滚动到底部（但仅在你*已经*滚动到底部时才滚动），我们需要在更新 DOM 之前测量它。

在 Svelte 4 中，我们用 `beforeUpdate` 实现，但这是个有缺陷的做法——它在*每次*更新前都会触发，无论是否相关。在下面的示例中，我们需要引入 `updatingMessages` 这样的检查，以确保有人切换深色模式时不会打乱滚动位置。

有了符文，我们可以使用 `$effect.pre`，它的行为与 `$effect` 相同，但在它之后调度的 DOM 更新之前运行（确切顺序见 [$effect.pre]($effect#$effect.pre)）。只要我们在副作用体内显式引用 `messages`，它就会在 `messages` 变化时运行，而*不会*在 `theme` 变化时运行。

因此，`beforeUpdate` 和同样麻烦的 `afterUpdate` 在 Svelte 5 中已被弃用。

- [Before](/playground/untitled#H4sIAAAAAAAAE31WXa_bNgz9K6yL1QmWOLlrC-w6H8MeBgwY9tY9NfdBtmlbiywZkpyPBfnvo2zLcZK28AWuRPGI5OGhkEuQc4EmiL9eAskqDOLg97oOZoE9125jDigs0t6oRqfOsjap5rXd7uTO8qpW2sIFEsyVxn_qjFmcAcstar-xPN3DFXKtKgi768IVgQku0ELj3Lgs_kZjWIEGNpAzYXDlHWyJFZI1zJjeh4O5uvl_DY8oUkVeVoFuJKYls-_CGYS25Aboj0EtWNqel0wWoBoLTGZgmdgDS9zW4Uz4NsrswPHoyutN4xInkylstnBxdmIhh8m7xzqmoNE2Wq46n1RJQzEbq4g-JQSl7e-HDx-GdaTy3KD9E3lRWvj5Zu9QX1QN20dj7zyHz8s-1S6lW7Cpz3RnXTcm04hIlfdFuO8p2mQ5-3a06cqjrn559bF_2NHOnRZ5I1PLlXQNyQT-hedMHeUEDyjtdMxsa4n2eIbNhlTwhyRthaOKOmYtniwF6pwt0wXa6MBEg0OibZec27gz_dk3UrZ6hB2LLYoiv521Yd8Gt-foTrfhiCDP0lC9VUUhcDLU49Xe_9943cNvEArHfAjxeBTovvXiNpFynfEDpIIZs9kFbg52QbeNHWZzebz32s7xHco3nJAJl1nshmhz8dYOQJDyZetnbb2gTWe-vEeWlrfpZMavr56ldb29eNt6UXvgwgFbp_WC0tl2RK25rGk6lYz3nUI2lzvBXGHhPZPGWmKUXFNBKqdaW259wl_aHbiqoVIZdpE60Nax6IOujT0LbFFxIVTCxCRR2XloUcYNvSbnGHKBp763jHoj59xiZWJI0Wm0P_m3MSS985xkasn-cFq20xTDy3J5KFcjgUTD69BHdcHIjz431z28IqlxGcPSfdFnrGDZn6gD6lyo45zyHAD-btczf-98nhQxHEvKfeUtOVkSejD3q-9X7JbzjGtsdUxlKdFU8qGsT78uaw848syWMXz85Waq2Gnem4mAn3prweq4q6Y3JEpnqMmnPoFRgmd3ySW0LLRqSKlwYHriCvJvUs2yjMaaoA-XzTXLeGMe45zmhv_XAno3Mj0xF7USuqNvnE9H343QHlq-eAgxpbTPNR9yzUkgLjwSR0NK4wKoxy-jDg-9vy8sUSToakzW-9fX13Em9Q8T6Z26uZhBN36XUYo5q7ggLXBZoub2Ofv7g6GCZfTxe034NCjiudXj7Omla0eTfo7QBPOcYxbE7qG-vl3_B1G-_i_JCAAA)
- [After](/playground/untitled#H4sIAAAAAAAAE31WXa-jNhD9K7PsdknUQJLurtRLPqo-VKrU1327uQ8GBnBjbGSb5KZR_nvHgMlXtyIS9njO-MyZGZRzUHCBJkhez4FkNQZJ8HvTBLPAnhq3MQcUFmlvVKszZ1mbTPPGbndyZ3ndKG3hDJZne7hAoVUNYY8JV-RBPgIt2AprhA18MpZZnIQ50_twuvLHNRrDSjRXj9fwiCJTBLIKdCsxq5j9EM4gtBU3QD8GjWBZd14xWYJqLTCZg2ViDyx1W4cz4dv0hsiB49FRHkyfsCgws3GjcTKZwmYLZ2feWc9o1W8zJQ2Fb62i5JUQRNRHgs-fx3WsisKg_RN5WVn4-WrvUd9VA9tH4-AcwbfFQIpkLWByvWzqSe2sk3kyjUlOec_XPU-3TRaz_75tuvKoi19e3OvipSpamVmupJM2F_gXnnJ1lBM8oLQjHceys8R7PMFms4HwD2lRhzeEe-EsvluSrHe2TJdo4wMTLY48XKwPzm0KGm2r5ajFtRYU4TWOY7-ddWHfxhDP0QkQhnf5PWRnVVkKnIx8fZsOb5dR16nwG4TCCRdCMphWQ7z1_DoOcp3zA2SCGbPZBa5jd0G_TRxmc36Me-mG6A7l60XIlMs8ce2-OXtrDyBItdz6qVjPadObzx-RZdV1nJjx64tXad1sz962njceOHfAzmk9JzrbXqg1lw3NkZL7vgE257t-uMDcO6attSSokpmgFqVMO2U93e_dDlzOUKsc-3t6zNZp6K9cG3sS2KGSUqiUiUmq8tNYoJwbmvpTAoXA96GyjCojI26xNglk6DpwOPm7NdRYp4ia0JL94bTqRiGB5WJxqFY37RGPoz3c6i4jP3rcUA7wmhqNywQW7om_YQ2L4UQdUBdCHSPiOQJ8bFcxHzeK0jKBY0XcV95SkCWlD9t-9eOM3TLKucauiyktJdpaPqT19ddF4wFHntsqgS-_XE01e48GMwnw02AtWZP02QyGVOkcNfk072CU4PkduZSWpVYt9SkcmJ64hPwHpWF5ziVls3wIFmmW89Y83vMeGf5PBxjcyPSkXNy10J18t3x6-a6CDtBq6SGklNKeazFyLahB3PVIGo2UbhOgGi9vKjzW_j6xVFFD17difXx5ebll0vwvkcGpn4sZ9MN3vqFYsJoL6gUuK9TcPrO_PxgzWMRfflSEr2NHPJf6lj1957rRpH8CNMG84JgHidUtXt4u_wK21LXERAgAAA==)

```svelte
<script>
	import { ---beforeUpdate, afterUpdate,--- tick } from 'svelte';

	---let updatingMessages = false;---
	let theme = +++$state('dark')+++;
	let messages = +++$state([])+++;

	let viewport;

	---beforeUpdate(() => {---
	+++$effect.pre(() => {+++
		---if (!updatingMessages) return;---
		+++messages;+++
		const autoscroll = viewport && viewport.offsetHeight + viewport.scrollTop > viewport.scrollHeight - 50;

		if (autoscroll) {
			tick().then(() => {
				viewport.scrollTo(0, viewport.scrollHeight);
			});
		}

		---updatingMessages = false;---
	});

	function handleKeydown(event) {
		if (event.key === 'Enter') {
			const text = event.target.value;
			if (!text) return;

			---updatingMessages = true;---
			messages = [...messages, text];
			event.target.value = '';
		}
	}

	function toggle() {
		theme = theme === 'dark' ? 'light' : 'dark';
	}
</script>

<div class:dark={theme === 'dark'}>
	<div bind:this={viewport}>
		{#each messages as message}
			<p>{message}</p>
		{/each}
	</div>

	<input +++onkeydown+++={handleKeydown} />

	<button +++onclick+++={toggle}> Toggle dark mode </button>
</div>
```

## 核心要点总结

- Svelte 5 的组件生命周期只有创建与销毁，没有"更新前/后"钩子。
- `onMount` 在挂载后运行，可返回卸载清理函数；服务端组件中不运行。
- `onDestroy` 在卸载前运行，是唯一在服务端组件中运行的生命周期钩子。
- `tick` 等待状态变更应用后兑现，可确保读取到更新后的 UI。
- `beforeUpdate`/`afterUpdate` 已弃用，改用 `$effect.pre`/`$effect` 实现细粒度响应。

---

# <a id="doc-06-runtime-04-imperative-component-api"></a>命令式组件 API（Imperative component API）

每个 Svelte 应用都从命令式地创建根组件开始。在客户端，该组件被挂载到特定元素上。在服务端，你需要得到一串可以渲染的 HTML 字符串。以下函数帮助你完成这些任务。

## `mount`

实例化一个组件并将其挂载到给定的目标：

```js
// @errors: 2322
import { mount } from 'svelte';
import App from './App.svelte';

const app = mount(App, {
	target: document.querySelector('#app'),
	props: { some: 'property' }
});
```

每页可以挂载多个组件，也可以在应用内部挂载，例如创建提示组件并把它附加到悬停的元素上。

注意，与 Svelte 4 中调用 `new App(...)` 不同，副作用（包括 `onMount` 回调和动作函数）不会在 `mount` 期间运行。如果你需要强制待定副作用运行（例如在测试上下文中），可以用 `flushSync()`。

## `unmount`

卸载之前通过 [`mount`](#mount) 或 [`hydrate`](#hydrate) 创建的组件。

如果 `options.outro` 为 `true`，[过渡](transition)会在组件从 DOM 移除前播放：

```js
import { mount, unmount } from 'svelte';
import App from './App.svelte';

const app = mount(App, { target: document.body });

// later
unmount(app, { outro: true });
```

返回一个 `Promise`：若 `options.outro` 为 true，它在过渡完成后兑现，否则立即兑现。

## `render`

仅在服务端且使用 `server` 选项编译时可用。它接受一个组件并返回一个带 `body` 和 `head` 属性的对象，可用于在服务端渲染应用时填充 HTML：

```js
// @errors: 2724 2305 2307
import { render } from 'svelte/server';
import App from './App.svelte';

const result = render(App, {
	props: { some: 'property' }
});
result.body; // HTML for somewhere in this <body> tag
result.head; // HTML for somewhere in this <head> tag
```

## `hydrate`

与 `mount` 类似，但会复用目标内由 Svelte SSR 输出（来自 [`render`](#render) 函数）渲染的 HTML，并使其具有交互性：

```js
// @errors: 2322
import { hydrate } from 'svelte';
import App from './App.svelte';

const app = hydrate(App, {
	target: document.querySelector('#app'),
	props: { some: 'property' }
});
```

和 `mount` 一样，副作用不会在 `hydrate` 期间运行——如需运行，请紧随其后调用 `flushSync()`。

## 核心要点总结

- `mount` 实例化组件并挂载到目标；每页可挂载多个，副作用不在挂载期间运行，必要时用 `flushSync()`。
- `unmount` 卸载组件，`outro: true` 时播放过渡并返回在过渡后兑现的 Promise。
- `render` 仅服务端可用，返回 `body` 和 `head` HTML。
- `hydrate` 复用 SSR HTML 并使其可交互，与 `mount` 一样不运行副作用。

---

# <a id="doc-06-runtime-05-hydratable"></a> 可水合数据（Hydratable data）

在 Svelte 中，如果想在服务端渲染异步内容数据，只需 `await` 即可。这很棒！但它有个陷阱：在客户端水合这些内容时，Svelte 必须重做异步工作，无论耗时多久都会阻塞水合：

```svelte
<script>
  import { getUser } from 'my-database-library';

  // This will get the user on the server, render the user's name into the h1,
  // and then, during hydration on the client, it will get the user _again_,
  // blocking hydration until it's done.
  const user = await getUser();
</script>

<h1>{user.name}</h1>
```

这很愚蠢。既然已经在服务端完成了获取数据的辛苦工作，就不想在客户端水合时再做一遍。`hydratable` 是为解决此问题而构建的低层 API。你大概不常需要它——它会由你使用的数据获取库在幕后调用。例如，它支撑了 [SvelteKit 的远程函数](/docs/kit/remote-functions)。

修复上面的例子：

```svelte
<script>
  import { hydratable } from 'svelte';
  import { getUser } from 'my-database-library';

  // During server rendering, this will serialize and stash the result of `getUser`, associating
  // it with the provided key and baking it into the `head` content. During hydration, it will
  // look for the serialized version, returning it instead of running `getUser`. After hydration
  // is done, if it's called again, it'll simply invoke `getUser`.
  const user = await hydratable('user', () => getUser());
</script>

<h1>{user.name}</h1>
```

该 API 也可用于提供在服务端渲染与水合之间保持稳定的随机值或基于时间的值。例如，获得一个在水合时不会更新的随机数：

```ts
import { hydratable } from 'svelte';
const rand = hydratable('random', () => Math.random());
```

如果你是库作者，务必给 `hydratable` 值的键加上库名前缀，以免与其他库的键冲突。

## 序列化

`hydratable` 函数返回的所有数据都必须是可序列化的。但这并不意味着你只能使用 JSON——Svelte 使用 [`devalue`](https://npmjs.com/package/devalue)，它能序列化各种内容，包括 `Map`、`Set`、`URL` 和 `BigInt`。完整列表请查看其文档页面。此外，借助 Svelte 的一些魔法，你还可以放心使用 Promise：

```svelte
<script>
  import { hydratable } from 'svelte';
  const promises = hydratable('random', () => {
    return {
      one: Promise.resolve(1),
      two: Promise.resolve(2)
    }
  });
</script>

{await promises.one}
{await promises.two}
```


## CSP

`hydratable` 会向 `render` 返回的 `head` 添加一个内联 `<script>` 块。如果你使用[内容安全策略](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)（CSP），这个脚本很可能无法运行。可以给 `render` 提供 `nonce`：

```js
/// file: server.js
import { render } from 'svelte/server';
import App from './App.svelte';
// ---cut---
const nonce = crypto.randomUUID();

const { head, body } = await render(App, {
	csp: { nonce }
});
```

这会把 `nonce` 添加到脚本块，前提是你稍后会把同一个 nonce 添加到包含它的文档的 CSP 响应头中：

```js
/// file: server.js
let response = new Response();
let nonce = 'xyz123';
// ---cut---
response.headers.set(
  'Content-Security-Policy',
  `script-src 'nonce-${nonce}'`
 );
```

`nonce`（撇开英式俚语中的含义不谈，这里指"只用一次的数字"）必须只在为单个响应动态服务端渲染时使用，这一点至关重要。

如果相反你是预先生成静态 HTML，就必须改用哈希：

```js
/// file: server.js
import { render } from 'svelte/server';
import App from './App.svelte';
// ---cut---
const { head, body, hashes } = await render(App, {
	csp: { hash: true }
});
```

`hashes.script` 会是形如 `["sha256-abcd123"]` 的字符串数组。和 `nonce` 一样，哈希应写进 CSP 响应头：

```js
/// file: server.js
let response = new Response();
let hashes = { script: ['sha256-xyz123'] };
// ---cut---
response.headers.set(
  'Content-Security-Policy',
  `script-src ${hashes.script.map((hash) => `'${hash}'`).join(' ')}`
 );
```

如果可以，我们推荐使用 `nonce` 而非 hash，因为 `hash` 会干扰未来的流式 SSR。

## 核心要点总结

- `hydratable` 低层 API 避免服务端与客户端水合时重复异步工作，数据获取库常在幕后使用。
- 服务端序列化并烘焙结果到 `head`，水合时复用，水合后正常调用原函数。
- 可用于随机值/时间值的跨端稳定；键应加库名前缀避免冲突。
- 数据需可序列化，Svelte 用 `devalue` 支持 Map/Set/URL/BigInt 及 Promise。


- CSP 下用 `nonce`（动态渲染）或 `hash`（静态生成），推荐 `nonce`。

---

# <a id="doc-06-runtime-index"></a>运行时（Runtime）

本部分介绍 Svelte 的运行时 API：store、上下文、生命周期、命令式组件 API 与可水合数据。

## 核心要点总结

- Store：基于订阅契约的响应式值容器，`svelte/store` 提供常用实现。
- 上下文：跨层级传递值，按请求隔离，可配合响应式状态使用。
- 生命周期：`onMount`、`onDestroy`、`tick`，`beforeUpdate`/`afterUpdate` 已弃用。
- 命令式 API：`mount`、`unmount`、`render`、`hydrate`。
- 可水合数据：跨服务端与水合复用异步结果，支持 CSP 的 nonce/hash 配置。

---

# <a id="doc-07-misc-generated-browser-support-features"></a>浏览器特性支持

下表按特性列出各浏览器的最低支持版本。某些 Svelte 特性依赖较新的浏览器 API，因此其要求可能高于上一份整体浏览器支持表。

| 特性                                                               | Chrome/Edge | Firefox | Safari |
| ---------------------------------------------------------------- | ----------- | ------- | ------ |
| [`$state.snapshot`](/docs/svelte/\$state#\$state.snapshot)       | 98          | —       | 15.4   |
| [`bind:devicePixelContentBoxSize`](/docs/svelte/bind#Dimensions) | —           | —       | 不支持    |
| [`flip` from `svelte/animate`](/docs/svelte/svelte-animate#flip) | —           | 126     | —      |

## 核心要点总结

- 少数 Svelte 特性有比整体基线更高的最低浏览器版本要求。
- 表格列出 `$state.snapshot`、`bind:devicePixelContentBoxSize`、`flip` 等特性的逐浏览器支持情况。

---

# <a id="doc-07-misc-generated-browser-support"></a>浏览器支持

本表列出 Svelte 5 支持的最低浏览器版本。表中版本是运行 Svelte 应用所需的基线，实际项目还可能受到框架工具链或目标平台自身要求的限制。

| 浏览器               | 最低版本 |
| ----------------- | ---- |
| Chrome/Edge       | 96   |
| Firefox           | 95   |
| Firefox (Android) | 94   |
| Safari            | 15.2 |
| Opera             | 82   |
| Opera (Android)   | 67   |
| Samsung Internet  | 17.0 |
| Android WebView   | 96   |
| Internet Explorer | 不支持  |

> [!NOTE] 这相当于 [Baseline](https://web-platform-dx.github.io/baseline/) 的 2021 年目标。

## 核心要点总结

- Svelte 支持的最低浏览器版本基于其使用的浏览器 API。
- 主流浏览器最低版本约为 2021 年基线，Internet Explorer 不支持。

---

# <a id="doc-07-misc-01-best-practices"></a>最佳实践（Best practices）

本文档概述一些最佳实践，帮助你编写快速、健壮的 Svelte 应用。它也作为 `svelte-core-bestpractices` 技能提供给你的智能体使用。

## `$state`

只对*需要响应式*的变量使用 `$state` 符文——换句话说，即会导致 `$effect`、`$derived` 或模板表达式更新的变量。其他一切都可以用普通变量。

对象和数组（`$state({...})` 或 `$state([...])`）会变成深度响应式，即修改会触发更新。这有一个权衡：作为细粒度响应性的交换，对象必须被代理，存在性能开销。处理只会被重新赋值（而非修改）的大型对象时，改用 `$state.raw`。例如 API 响应常常如此。

## `$derived`

要从状态计算值，用 `$derived` 而不是 `$effect`：

```js
// @errors: 2451
let num = 0;
// ---cut---
// do this
let square = $derived(num * num);

// don't do this
let square;

$effect(() => {
	square = num * num;
});
```

> [!NOTE] `$derived` 接受一个*表达式*，\_而不是_函数。如果需要使用函数（例如表达式很复杂），请用 `$derived.by`。

派生值是可写的——你可以给它赋值，就像 `$state` 一样，区别在于其表达式变化时它会重新求值。

如果派生表达式是对象或数组，它会原样返回——*不会*变成深度响应式。不过在极少数需要这样做的情况下，可以在 `$derived.by` 内部使用 `$state`。

## `$effect`

副作用是一个逃生舱，大多应避免使用。尤其要避免在副作用中更新状态。

- 如果需要把状态同步到 D3 等外部库，通常用 [`{@attach ...}`](@attach) 更整洁
- 如果需要响应交互运行代码，把代码直接放进事件处理器，或酌情使用[函数绑定](bind#Function-bindings)
- 如果需要打印值用于调试，用 [`$inspect`](\$inspect)
- 如果需要观察 Svelte 外部的东西，用 [`createSubscriber`](svelte-reactivity#createSubscriber)

永远不要把副作用内容包裹在 `if (browser) {...}` 之类的判断中——副作用不会在服务端运行。

## `$props`

把属性当作会变化的值来对待。例如，依赖属性的值通常应使用 `$derived`：

```js
// @errors: 2451
let { type } = $props();

// do this
let color = $derived(type === 'danger' ? 'red' : 'green');

// don't do this — `color` will not update if `type` changes
let color = type === 'danger' ? 'red' : 'green';
```

## `$inspect.trace`

`$inspect.trace` 是响应性调试工具。如果某处没有正确更新或运行次数超出预期，可以把 `$inspect.trace(label)` 作为 `$effect` 或 `$derived.by`（或它们调用的任何函数）的首行，以追踪依赖并找出是哪个依赖触发了更新。

## `#key` 块

虽然 `#key` 块在希望某表达式变化时运行过渡/动画时很有用，但它的开销可能很大——每次都会卸载其中的每个元素/组件，因此应谨慎使用。例如，与其用 `#key` 让子组件的 `<script>` 表达式重新运行，不如把这些表达式包裹进 `$derived`。

## 事件

任何以 `on` 开头的元素属性都会被视为事件监听器：

```svelte
<button onclick={() => {...}}>click me</button>


<button {onclick}>...</button>


<button {...props}>...</button>
```

如果需要给 `window` 或 `document` 附加监听器，可以用 `<svelte:window>` 和 `<svelte:document>`：

```svelte
<svelte:window onkeydown={...} />
<svelte:document onvisibilitychange={...} />
```

避免为此使用 `onMount` 或 `$effect`。

## 代码片段

[代码片段](snippet)是定义可复用标记块的方式，可用 [`{@render ...}`](@render) 标签实例化，或作为属性传给组件。它们必须在模板内声明。

```svelte
{#snippet greeting(name)}
  <p>hello {name}!</p>
{/snippet}

{@render greeting('world')}
```

> [!NOTE] 在组件顶层（即不在元素或块内）声明的代码片段可以在 `<script>` 中引用。不引用组件状态的代码片段也可在 `<script module>` 中使用，此时可以导出供其他组件使用。

## Each 块

优先使用[带键的 each 块](each#Keyed-each-blocks)——这让 Svelte 能精准插入或移除项，而不是更新已有项对应的 DOM，从而提升性能。

> [!NOTE] 键*必须*唯一标识对象。不要用索引作为键。

如果需要修改条目（例如用 `bind:value={item.count}`），避免解构。

## 在 CSS 中使用 JavaScript 变量

如果想在 CSS 中使用 JS 变量，可以用 `style:` 指令设置 CSS 自定义属性。

```svelte
<div style:--columns={columns}>...</div>
```

然后可以在组件的 `<style>` 中引用 `var(--columns)`。

## 为子组件设置样式

组件 `<style>` 中的 CSS 限定在该组件作用域内。如果父组件需要控制子组件的样式，推荐方式是使用 CSS 自定义属性：

```svelte

<Child --color="red" />


<h1>Hello</h1>

<style>
	h1 {
		color: var(--color);
	}
</style>
```

如果这不可行（例如子组件来自库），可以用 `:global` 覆盖样式：

```svelte
<div>
	<Child />
</div>

<style>
	div :global {
		h1 {
			color: red;
		}
	}
</style>
```

## 上下文

考虑使用上下文，而不是在共享模块中声明状态。这会把状态限定在应用需要它的部分，并消除服务端渲染时状态在用户间泄漏的可能。

用 `createContext` 而不是 `setContext` 和 `getContext`，因为它提供类型安全。

## 异步 Svelte

如果使用 5.36 或更高版本，可以用 [await 表达式](await-expressions)和 [hydratable](hydratable) 在组件内直接使用 Promise。注意，这些功能尚不被认为完全稳定，需要在 `vite.config.js` 的插件选项或 `svelte.config.js` 中启用 `experimental.async` 选项。

## 避免使用旧版特性

新代码始终使用符文模式，并避免已有更现代替代方案的特性：

- 用 `$state` 代替隐式响应性（如 `let count = 0; count += 1`）
- 用 `$derived` 和 `$effect` 代替 `$:` 赋值和语句（但只在没有更好方案时才用副作用）
- 用 `$props` 代替 `export let`、`$$props` 和 `$$restProps`
- 用 `onclick={...}` 代替 `on:click={...}`
- 用 `{#snippet ...}` 和 `{@render ...}` 代替 `<slot>`、`$$slots` 和 `<svelte:fragment>`
- 用 `<DynamicComponent>` 代替 `<svelte:component this={DynamicComponent}>`
- 用 `import Self from './ThisComponent.svelte'` 和 `<Self>` 代替 `<svelte:self>`
- 用带 `$state` 字段的类在组件间共享响应性，而不是用 store
- 用 `{@attach ...}` 代替 `use:action`
- 在 `class` 属性中用 clsx 风格的数组和对象，而不是 `class:` 指令

## 核心要点总结

- 只对需要响应式的变量用 `$state`；大型只重赋值的对象用 `$state.raw`。
- 计算值用 `$derived`（或 `$derived.by`），避免用 `$effect` 同步状态。
- `$effect` 是逃生舱：避免在其中更新状态，用 attach、事件处理器、`$inspect`、`createSubscriber` 替代。
- 属性视为会变化，依赖值用 `$derived`；`#key` 开销大，慎用。
- 优先带键 each 块，键必须唯一且不要用索引。
- 用 CSS 自定义属性从父组件控制子组件样式，用 `:global` 覆盖第三方样式。
- 用 `createContext`、`await` 表达式与 `hydratable`，新代码避免所有旧版特性。

---

# <a id="doc-07-misc-02-testing"></a> 测试（Testing）

测试帮助你编写和维护代码，并防止回归。测试框架为此提供帮助，让你描述关于代码应如何行为的断言或期望。Svelte 对你使用的测试框架没有偏好——可以用 [Vitest](https://vitest.dev/)、[Jasmine](https://jasmine.github.io/)、[Cypress](https://www.cypress.io/) 和 [Playwright](https://playwright.dev/) 等方案编写单元测试、集成测试和端到端测试。



## 用 Vitest 做单元测试和组件测试

单元测试让你测试代码中小的、隔离的部分。集成测试让你测试应用各部分是否能协同工作。如果使用 Vite（包括通过 SvelteKit），推荐使用 [Vitest](https://vitest.dev/)。可以用 Svelte CLI 在项目创建时或之后[设置 Vitest](/docs/cli/vitest)。

手动设置 Vitest，先安装：

```sh
npm install -D vitest
```

然后调整 `vite.config.js`：

```js
/// file: vite.config.js
import { defineConfig } from +++'vitest/config'+++;

export default defineConfig({
	// ...
	// Tell Vitest to use the `browser` entry points in `package.json` files, even though it's running in Node
	resolve: process.env.VITEST
		? {
				conditions: ['browser']
			}
		: undefined
});
```

> [!NOTE] 如果不想让所有包都加载浏览器版本（例如你还要测试后端库），[可能需要改用别名配置](https://github.com/testing-library/svelte-testing-library/issues/222#issuecomment-1909993331)

现在可以为 `.js/.ts` 文件中的代码编写单元测试：

```js
/// file: multiplier.svelte.test.js
// @filename: multiplier.svelte.ts
export function multiplier(initial: number, k: number) {
	let count = $state(initial);

	return {
		get value() {
			return count * k;
		},
		set: (c: number) => {
			count = c;
		}
	};
}
// @filename: multiplier.svelte.test.js
// ---cut---
import { flushSync } from 'svelte';
import { expect, test } from 'vitest';
import { multiplier } from './multiplier.svelte.js';

test('Multiplier', () => {
	let double = multiplier(0, 2);

	expect(double.value).toEqual(0);

	double.set(5);

	expect(double.value).toEqual(10);
});
```

```js
/// file: multiplier.svelte.js
/**
 * @param {number} initial
 * @param {number} k
 */
export function multiplier(initial, k) {
	let count = $state(initial);

	return {
		get value() {
			return count * k;
		},
		/** @param {number} c */
		set: (c) => {
			count = c;
		}
	};
}
```


### 在测试文件中使用符文

由于 Vitest 处理测试文件的方式与源文件相同，只要文件名包含 `.svelte`，就可以在测试中使用符文：

```js
/// file: multiplier.svelte.test.js
// @filename: multiplier.svelte.ts
export function multiplier(getCount: () => number, k: number) {
	return {
		get value() {
			return getCount() * k;
		}
	};
}
// @filename: multiplier.svelte.test.js
// ---cut---
import { flushSync } from 'svelte';
import { expect, test } from 'vitest';
import { multiplier } from './multiplier.svelte.js';

test('Multiplier', () => {
	let count = $state(0);
	let double = multiplier(() => count, 2);

	expect(double.value).toEqual(0);

	count = 5;

	expect(double.value).toEqual(10);
});
```

```js
/// file: multiplier.svelte.js
/**
 * @param {() => number} getCount
 * @param {number} k
 */
export function multiplier(getCount, k) {
	return {
		get value() {
			return getCount() * k;
		}
	};
}
```

如果被测试的代码使用副作用，需要把测试包裹在 `$effect.root` 中：

```js
/// file: logger.svelte.test.js
// @filename: logger.svelte.ts
export function logger(fn: () => void) {}
// @filename: logger.svelte.test.js
// ---cut---
import { flushSync } from 'svelte';
import { expect, test } from 'vitest';
import { logger } from './logger.svelte.js';

test('Effect', () => {
	const cleanup = $effect.root(() => {
		let count = $state(0);

		// logger uses an $effect to log updates of its input
		let log = logger(() => count);

		// effects normally run after a microtask,
		// use flushSync to execute all pending effects synchronously
		flushSync();
		expect(log).toEqual([0]);

		count = 1;
		flushSync();

		expect(log).toEqual([0, 1]);
	});

	cleanup();
});
```

```js
/// file: logger.svelte.js
/**
 * @param {() => any} getValue
 */
export function logger(getValue) {
	/** @type {any[]} */
	let log = [];

	$effect(() => {
		log.push(getValue());
	});

	return log;
}
```


### 组件测试

可以隔离测试组件，让你在浏览器（真实或模拟）中渲染它们、模拟行为并断言结果，而无需启动整个应用。

> [!NOTE] 写组件测试前，先想想是否真的需要测试组件本身，还是其实要测的是组件*内部*的逻辑。如果是后者，考虑把逻辑抽取出来单独测试，免去组件的开销。

首先安装 jsdom（一个提供 DOM API 垫片库的库）：

```sh
npm install -D jsdom
```

然后调整 `vite.config.js`：

```js
/// file: vite.config.js
import { defineConfig } from 'vitest/config';

export default defineConfig({
	plugins: [
		/* ... */
	],
	test: {
		// If you are testing components client-side, you need to set up a DOM environment.
		// If not all your files should have this environment, you can use a
		// `// @vitest-environment jsdom` comment at the top of the test files instead.
		environment: 'jsdom'
	},
	// Tell Vitest to use the `browser` entry points in `package.json` files, even though it's running in Node
	resolve: process.env.VITEST
		? {
				conditions: ['browser']
			}
		: undefined
});
```

之后可以创建测试文件，导入要测试的组件，以编程方式与之交互并对结果写期望：

```js
/// file: component.test.js
import { flushSync, mount, unmount } from 'svelte';
import { expect, test } from 'vitest';
import Component from './Component.svelte';

test('Component', () => {
	// Instantiate the component using Svelte's `mount` API
	const component = mount(Component, {
		target: document.body, // `document` exists because of jsdom
		props: { initial: 0 }
	});

	expect(document.body.innerHTML).toBe('<button>0</button>');

	// Click the button, then flush the changes so you can synchronously write expectations
	document.body.querySelector('button')?.click();
	flushSync();

	expect(document.body.innerHTML).toBe('<button>1</button>');

	// Remove the component from the DOM
	unmount(component);
});
```

虽然这个过程很直接，但它是低层的，也有点脆弱，因为组件的确切结构可能频繁变化。[@testing-library/svelte](https://testing-library.com/docs/svelte-testing-library/intro/) 等工具可以简化测试。上面的测试可以改写为：

```js
// @errors: 2339
/// file: component.test.js
import { render, screen } from '@testing-library/svelte';
import userEvent from '@testing-library/user-event';
import { expect, test } from 'vitest';
import Component from './Component.svelte';

test('Component', async () => {
	const user = userEvent.setup();
	render(Component);

	const button = screen.getByRole('button');
	expect(button).toHaveTextContent(0);

	await user.click(button);
	expect(button).toHaveTextContent(1);
});
```

写涉及双向绑定、上下文或代码片段属性的组件测试时，最好为特定测试创建一个包装组件并与之交互。`@testing-library/svelte` 包含一些[示例](https://testing-library.com/docs/svelte-testing-library/example)。


## 用 Storybook 做组件测试

[Storybook](https://storybook.js.org) 是开发和记录 UI 组件的工具，也可用于测试组件。它使用 Vitest 的浏览器模式运行，在真实浏览器中渲染组件，提供最真实的测试环境。

首先用 `npx sv add storybook` 在项目安装 Storybook（[使用 Svelte CLI](/docs/cli/storybook)），并选择包含测试功能的推荐配置。如果已在使用 Storybook，或想了解更多 Storybook 测试能力，请阅读 [Storybook 测试文档](https://storybook.js.org/docs/writing-tests?renderer=svelte)。

可以为组件变体创建 story，并用 [play 函数](https://storybook.js.org/docs/writing-tests/interaction-testing?renderer=svelte#writing-interaction-tests)测试交互，它让你模拟行为并使用 Testing Library 和 Vitest API 做断言。下面是两个可测试的 story 示例，一个渲染空的 LoginForm 组件，一个模拟用户填写表单：

```svelte
/// file: LoginForm.stories.svelte
<script module>
	import { defineMeta } from '@storybook/addon-svelte-csf';
	import { expect, fn } from 'storybook/test';

	import LoginForm from './LoginForm.svelte';

	const { Story } = defineMeta({
		component: LoginForm,
		args: {
			// Pass a mock function to the `onSubmit` prop
			onSubmit: fn(),
		}
	});
</script>

<Story name="Empty Form" />

<Story
	name="Filled Form"
	play={async ({ args, canvas, userEvent }) => {
		// Simulate a user filling out the form
		await userEvent.type(canvas.getByTestId('email'), 'email@provider.com');
		await userEvent.type(canvas.getByTestId('password'), 'a-random-password');
		await userEvent.click(canvas.getByRole('button'));

		// Run assertions
		await expect(args.onSubmit).toHaveBeenCalledTimes(1);
		await expect(canvas.getByText('You’re in!')).toBeInTheDocument();
	}}
/>
```


## 用 Playwright 做端到端测试

E2E（"end to end"的缩写）测试让你从用户视角测试整个应用。本节以 [Playwright](https://playwright.dev/) 为例，但你也可以用 [Cypress](https://www.cypress.io/) 或 [NightwatchJS](https://nightwatchjs.org/) 等其他方案。

可以用 Svelte CLI 在项目创建时或之后[设置 Playwright](/docs/cli/playwright)。也可以[用 `npm init playwright` 设置](https://playwright.dev/docs/intro)。此外，你可能还想安装 IDE 插件，如 [VS Code 扩展](https://playwright.dev/docs/getting-started-vscode)，以便在 IDE 内执行测试。

如果运行了 `npm init playwright` 或没使用 Vite，可能需要调整 Playwright 配置，告诉它在运行测试前做什么——主要是在某个端口启动应用。例如：

```js
/// file: playwright.config.js
const config = {
	webServer: {
		command: 'npm run build && npm run preview',
		port: 4173
	},
	testDir: 'tests',
	testMatch: /(.+\.)?(test|spec)\.[jt]s/
};

export default config;
```

现在可以开始写测试。这些测试完全不感知 Svelte 框架，主要与 DOM 交互并写断言。

```js
// @errors: 2307 7031
/// file: tests/hello-world.spec.js
import { expect, test } from '@playwright/test';

test('home page has expected h1', async ({ page }) => {
	await page.goto('/');
	await expect(page.locator('h1')).toBeVisible();
});
```

## 核心要点总结

- Svelte 不限定测试框架，可用 Vitest、Jasmine、Cypress、Playwright 做单元、集成与 E2E 测试。
- Vitest 配合 Vite，需配置 `resolve.conditions: ['browser']`；测试文件中可用符文（文件名含 `.svelte`）。
- 涉及副作用的测试要包裹在 `$effect.root` 中，并用 `flushSync()` 同步执行。
- 组件测试可用 jsdom + `mount`/`unmount`，或用 `@testing-library/svelte` 简化；复杂场景用包装组件。
- Storybook 用浏览器模式与 play 函数测试组件交互。
- Playwright 做端到端测试，需配置 webServer 启动应用。

---

# <a id="doc-07-misc-03-typescript"></a>TypeScript（类型支持）

可以在 Svelte 组件中使用 TypeScript。[Svelte VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode)等 IDE 扩展会在编辑器中直接帮你发现错误，[`svelte-check`](https://www.npmjs.com/package/svelte-check) 则在命令行做同样的事，可集成进 CI。

## `<script lang="ts">`

要在 Svelte 组件中使用 TypeScript，给 `script` 标签添加 `lang="ts"`：

```svelte
<script lang="ts">
	let name: string = 'world';

	function greet(name: string) {
		alert(`Hello, ${name}!`);
	}
</script>

<button onclick={(e: Event) => greet(e.target.innerText)}>
	{name as string}
</button>
```

这样可以使用 TypeScript 的*仅类型*特性，即所有在转译为 JavaScript 时会消失的特性，如类型标注或接口声明。需要 TypeScript 编译器输出实际代码的特性不受支持，包括：

- 使用枚举（enum）
- 在构造函数中使用 `private`、`protected` 或 `public` 修饰符并配合初始化器
- 使用尚未成为 ECMAScript 标准一部分（即 TC39 流程未到阶段 4）的特性，因而我们用于解析 JavaScript 的解析器 Acorn 尚未实现

如果想使用这些特性，需要设置 `script` 预处理器。

## 预处理器设置

要在 Svelte 组件中使用非仅类型的 TypeScript 特性，需要添加一个把 TypeScript 转换为 JavaScript 的预处理器。

### 使用 Vite

如果使用 SvelteKit，或*不*使用 SvelteKit 的 Vite，可以在配置文件中使用 `@sveltejs/vite-plugin-svelte` 的 `vitePreprocess`：

```ts
/// file: svelte.config.js
// @noErrors
import { vitePreprocess } from '@sveltejs/vite-plugin-svelte';

const config = {
	// Note the additional `{ script: true }`
	preprocess: vitePreprocess({ script: true })
};

export default config;
```

### 使用其他构建工具

如果改用 Rollup（通过 [rollup-plugin-svelte](https://github.com/sveltejs/rollup-plugin-svelte)）或 Webpack（通过 [svelte-loader](https://github.com/sveltejs/svelte-loader)），安装 `typescript` 和 `svelte-preprocess`，并把预处理器加到插件配置中。更多信息见各插件的 README。

> [!NOTE] 如果开始新项目，我们推荐使用 SvelteKit 或 Vite

## tsconfig.json 设置

使用 TypeScript 时，确保 `tsconfig.json` 设置正确。

- [`target`](https://www.typescriptlang.org/tsconfig/#target) 至少为 `ES2015`，以免类被编译为函数
- 把 [`verbatimModuleSyntax`](https://www.typescriptlang.org/tsconfig/#verbatimModuleSyntax) 设为 `true`，让导入保持原样
- 把 [`isolatedModules`](https://www.typescriptlang.org/tsconfig/#isolatedModules) 设为 `true`，让每个文件独立检查。TypeScript 有些特性需要跨文件分析和编译，而 Svelte 编译器和 Vite 等工具不做这些。

## 标注 `$props`

像标注具有某些属性的普通对象一样标注 `$props`。

```svelte
<script lang="ts">
	import type { Snippet } from 'svelte';

	interface Props {
		requiredProperty: number;
		optionalProperty?: boolean;
		snippetWithStringArgument: Snippet<[string]>;
		eventHandler: (arg: string) => void;
		[key: string]: unknown;
	}

	let {
		requiredProperty,
		optionalProperty,
		snippetWithStringArgument,
		eventHandler,
		...everythingElse
	}: Props = $props();
</script>

<button onclick={() => eventHandler('clicked button')}>
	{@render snippetWithStringArgument('hello')}
</button>
```

## 泛型 `$props`

组件可以在属性之间声明泛型关系。例如一个通用列表组件接收条目列表和一个接收列表中条目的回调属性。要声明 `items` 属性与 `select` 回调操作同一类型，在 `script` 标签上加 `generics` 属性：

```svelte
<script lang="ts" generics="Item extends { text: string }">
	interface Props {
		items: Item[];
		select(item: Item): void;
	}

	let { items, select }: Props = $props();
</script>

{#each items as item}
	<button onclick={() => select(item)}>
		{item.text}
	</button>
{/each}
```

`generics` 的内容就是你会放在泛型函数 `<...>` 标签之间的内容。换句话说，可以使用多个泛型、`extends` 和回退类型。

## 标注包装组件

如果要写一个包装原生元素的组件，可能希望把底层元素的所有属性暴露给用户。此时使用（或扩展）`svelte/elements` 提供的接口之一。下面是 `Button` 组件的示例：

```svelte
<script lang="ts">
	import type { HTMLButtonAttributes } from 'svelte/elements';

	let { children, ...rest }: HTMLButtonAttributes = $props();
</script>

<button {...rest}>
	{@render children?.()}
</button>
```

并非所有元素都有专门的类型定义。对没有的元素，使用 `SvelteHTMLElements`：

```svelte
<script lang="ts">
	import type { SvelteHTMLElements } from 'svelte/elements';

	let { children, ...rest }: SvelteHTMLElements['div'] = $props();
</script>

<div {...rest}>
	{@render children?.()}
</div>
```

## 标注 `$state`

可以像标注其他变量一样标注 `$state`。

```ts
let count: number = $state(0);
```

如果不给 `$state` 初始值，其类型的一部分会是 `undefined`。

```ts
// @noErrors
// Error: Type 'number | undefined' is not assignable to type 'number'
let count: number = $state();
```

|                                                      |              |
| ---------------------------------------------------- | ------------ |
| 可以直接把类型作为泛型参数传入以安全处理这种情况。TypeScript 会把变量推断为 \`number | undefined\`。 |

```ts
let count = $state<number>();
```

如果确定变量在首次使用*之前*一定会被定义，使用 `as` 类型转换。这在类的上下文中特别有用：

```ts
class Counter {
	count = $state() as number;
	constructor(initial: number) {
		this.count = initial;
	}
}
```


## `Component` 类型

Svelte 组件的类型是 `Component`。可以用它及相关类型表达各种约束。

把它与动态组件结合，限制可传给它的组件种类：

```svelte
<script lang="ts">
	import type { Component } from 'svelte';

	interface Props {
		// only components that have at most the "prop"
		// property required can be passed
		DynamicComponent: Component<{ prop: string }>;
	}

	let { DynamicComponent }: Props = $props();
</script>

<DynamicComponent prop="foo" />
```

> [!LEGACY] 在 Svelte 4 中，组件的类型是 `SvelteComponent`

要从组件中提取属性，用 `ComponentProps`。

```ts
import type { Component, ComponentProps } from 'svelte';
import MyComponent from './MyComponent.svelte';

function withProps<TComponent extends Component<any>>(
	component: TComponent,
	props: ComponentProps<TComponent>
) {}

// Errors if the second argument is not the correct props expected
// by the component in the first argument.
withProps(MyComponent, { foo: 'bar' });
```

要声明一个变量期望组件的构造函数或实例类型：

```svelte
<script lang="ts">
	import MyComponent from './MyComponent.svelte';

	let componentConstructor: typeof MyComponent = MyComponent;
	let componentInstance: MyComponent;
</script>

<MyComponent bind:this={componentInstance} />
```


## 增强内置 DOM 类型

Svelte 尽力提供所有存在的 HTML DOM 类型。有时你可能想使用实验性属性或来自动作自定义事件。此时 TypeScript 会抛出类型错误，说它不认识这些类型。如果是非实验性的标准属性/事件，很可能是我们的 [HTML 类型定义](https://github.com/sveltejs/svelte/blob/main/packages/svelte/elements.d.ts)中缺失。欢迎提 issue 和/或 PR 修复。

如果是自定义或实验性属性/事件，可以通过扩充 `svelte/elements` 模块来增强类型：

```ts
/// file: additional-svelte-typings.d.ts
import { HTMLButtonAttributes } from 'svelte/elements';

declare module 'svelte/elements' {
	// add a new element
	export interface SvelteHTMLElements {
		'custom-button': HTMLButtonAttributes;
	}

	// add a new global attribute that is available on all html elements
	export interface HTMLAttributes<T> {
		globalattribute?: string;
	}

	// add a new attribute for button elements
	export interface HTMLButtonAttributes {
		veryexperimentalattribute?: string;
	}
}

export {}; // ensure this is not an ambient module, else types will be overridden instead of augmented
```

然后确保 `d.ts` 文件在 `tsconfig.json` 中被引用。如果其中有类似 `"include": ["src/**/*"]` 的配置且 `d.ts` 文件在 `src` 内，应该就能工作。可能需要重新加载才能生效。

## 核心要点总结

- Svelte 组件可用 TypeScript；`lang="ts"` 只支持仅类型特性，需预处理器才能用枚举等需输出代码的特性。
- Vite 用 `vitePreprocess({ script: true })`；其他打包工具用 `svelte-preprocess`。
- tsconfig 需 `target ≥ ES2015`、`verbatimModuleSyntax: true`、`isolatedModules: true`。
- `$props` 用接口标注，支持泛型 `generics` 属性；包装元素用 `svelte/elements` 类型。
- `$state` 可标注类型或用泛型；未初始化时用 `as` 断言。
- `Component`/`ComponentProps` 类型用于约束动态组件；可通过模块扩充增强 DOM 类型。

---

# <a id="doc-07-misc-04-custom-elements"></a> 自定义元素（Custom elements）

Svelte 组件也可以用 `customElement: true` 编译器选项编译为自定义元素（即 Web 组件）。应使用 `<svelte:options>` [元素](svelte-options)为组件指定标签名。在自定义元素内，可以通过 [`$host`](https://svelte.dev/docs/svelte/\$host) 符文访问宿主元素。

```svelte
<svelte:options customElement="my-element" />

<script>
	let { name = 'world' } = $props();
</script>

<h1>Hello {name}!</h1>
<slot />
```

对于不想暴露的内部组件，可以省略标签名，像普通 Svelte 组件一样使用。组件的使用者之后仍可在需要时命名它，使用静态 `element` 属性（包含自定义元素构造函数，当 `customElement` 编译器选项为 `true` 时可用）：

```js
// @noErrors
import MyElement from './MyElement.svelte';

customElements.define('my-element', MyElement.element);
```

自定义元素一旦定义，就可以作为普通 DOM 元素使用：

```js
document.body.innerHTML = `
	<my-element>
		<p>This is some slotted content</p>
	</my-element>
`;
```

任何[属性](basic-markup#Component-props)都会作为 DOM 元素的 property 暴露（在可能的情况下也可作为 attribute 读写）。

```js
// @noErrors
const el = document.querySelector('my-element');

// get the current value of the 'name' prop
console.log(el.name);

// set a new value, updating the shadow DOM
el.name = 'everybody';
```

注意，需要显式列出所有属性，即只写 `let props = $props()` 而不在[组件选项](#Component-options)中声明 `props`，意味着 Svelte 无法知道哪些属性要作为 DOM 元素的 property 暴露。

## 组件生命周期

自定义元素通过包装方式从 Svelte 组件创建。这意味着内部 Svelte 组件并不知道自己是自定义元素。自定义元素包装器负责妥善处理其生命周期。

自定义元素创建时，它包装的 Svelte 组件*不会*立即创建。它只在 `connectedCallback` 调用后的下一个 tick 创建。在元素插入 DOM 前赋给它的属性会被临时保存，然后在组件创建时设置，因此值不会丢失。不过，在自定义元素上调用导出函数则不行——它们只在元素挂载后才可用。如果需要在组件创建前调用函数，可以用 [`extend` 选项](#Component-options)绕过。

用 Svelte 编写的自定义元素被创建或更新时，shadow DOM 会在下一个 tick（而非立即）反映新值。这样更新可以被批处理，并且临时（同步）把元素从 DOM 移走的 DOM 移动操作不会导致内部组件卸载。

内部 Svelte 组件在 `disconnectedCallback` 调用后的下一个 tick 被销毁。


<a id="Component-options"></a>
## 组件选项

构造自定义元素时，自 Svelte 4 起，可以通过在 `<svelte:options>` 中把 `customElement` 定义为对象来定制若干方面。该对象可包含以下属性：

- `tag: string`：自定义元素名称的可选 `tag` 属性。若设置，导入该组件时会用文档的 `customElements` 注册表定义此标签名的自定义元素。
- `shadow`：修改 shadow root 属性的可选属性。接受以下值：
  - `"none"`：不创建 shadow root。注意样式不再被封装，且不能使用插槽。
  - `"open"`：以 `mode: "open"` 选项创建 shadow root。
  - [`ShadowRootInit`](https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow#options)：可以传入一个设置对象，创建 shadow root 时传给 `attachShadow()`。
- `props`：修改组件属性某些细节和行为的可选属性。提供以下设置：
  - `attribute: string`：要更新自定义元素的属性，有两种方式：如上所示设置自定义元素引用上的 property，或使用 HTML attribute。后者默认 attribute 名是 property 名的小写形式。通过 `attribute: "<desired name>"` 修改。
  - `reflect: boolean`：默认更新后的属性值不会回写到 DOM。设置 `reflect: true` 启用此行为。  
    |  |  |  |  |  |  
    | --- | --- | --- | --- | --- |
  - `type: 'String' | 'Boolean' | 'Number' | 'Array' | 'Object'`：在 attribute 值与 prop 值相互转换时，prop 值默认假定为 `String`。这可能不准确。例如数字类型用 `type: "Number"` 定义。
    - 不需要列出所有属性，未列出的使用默认设置。
- `extend`：期望一个函数作为参数的可选属性。它接收 Svelte 生成的自定义元素类，并期望你返回一个自定义元素类。当你对自定义元素生命周期有非常特定的要求，或想增强该类（例如用 [ElementInternals](https://developer.mozilla.org/en-US/docs/Web/API/ElementInternals#examples) 更好地集成 HTML 表单）时很有用。

```svelte
<svelte:options
	customElement={{
		tag: 'custom-element',
		shadow: {
			mode: import.meta.env.DEV ? 'open' : 'closed',
			clonable: true,
			// ...
		},
		props: {
			name: { reflect: true, type: 'Number', attribute: 'element-index' }
		},
		extend: (customElementConstructor) => {
			// Extend the class so we can let it participate in HTML forms
			return class extends customElementConstructor {
				static formAssociated = true;

				constructor() {
					super();
					this.attachedInternals = this.attachInternals();
				}

				// Add the function here, not below in the component so that
				// it's always available, not just when the inner Svelte component
				// is mounted
				randomIndex() {
					this.elementIndex = Math.random();
				}
			};
		}
	}}
/>

<script>
	let { elementIndex, attachedInternals } = $props();
	// ...
	function check() {
		attachedInternals.checkValidity();
	}
</script>

...
```

> [!NOTE] 虽然 `extend` 函数支持 TypeScript，但有限制：必须给其中一个 script 设置 `lang="ts"`，且只能使用[可擦除语法](https://www.typescriptlang.org/tsconfig/#erasableSyntaxOnly)。它们不经过 script 预处理器处理。


## 注意事项与限制

自定义元素是把组件打包供非 Svelte 应用使用的有效方式，因为它们能配合原生 HTML/JavaScript 以及[大多数框架](https://custom-elements-everywhere.com/)工作。但有几点重要差异：

- 样式是*封装*的，而不只是*作用域化*（除非设置 `shadow: "none"`）。这意味着任何非组件样式（如 `global.css` 中的）都不会作用于自定义元素，包括带 `:global(...)` 修饰符的样式
- 样式不会被提取为单独的 .css 文件，而是作为 JavaScript 字符串内联进组件
- 自定义元素通常不适合服务端渲染，因为 shadow DOM 在 JavaScript 加载前不可见
- 在 Svelte 中，插槽内容*惰性*渲染；在 DOM 中则*立即*渲染。换句话说，即使组件的 `<slot>` 元素在 `{#if ...}` 块内，插槽内容也总会被创建。类似地，把 `<slot>` 放在 `{#each ...}` 块内不会导致插槽内容被渲染多次
- 已弃用的 `let:` 指令无效，因为自定义元素无法向填充插槽的父组件传递数据
- 支持旧浏览器需要 polyfill
- 可以在自定义元素内的普通 Svelte 组件之间使用 Svelte 的上下文特性，但不能跨自定义元素使用。换句话说，不能在父自定义元素上 `setContext` 然后在子自定义元素中用 `getContext` 读取
- 不要声明以 `on` 开头的 property 或 attribute，因为它们的用法会被解释为事件监听器。换句话说，Svelte 把 `<custom-element oneworld={true}></custom-element>` 当作 `customElement.addEventListener('eworld', true)`（而不是 `customElement.oneworld = true`）

## 核心要点总结

- Svelte 组件可用 `customElement: true` 编译为自定义元素，用 `<svelte:options customElement="...">` 指定标签名。
- `$host` 访问宿主元素；静态 `element` 属性可用于手动 `customElements.define`。
- 属性作为 DOM property 暴露，需在组件选项中显式列出。
- 包装器延迟创建内部组件；属性赋值会暂存，导出函数仅挂载后可用。
- 组件选项支持 `tag`、`shadow`、`props`、`extend`。
- 限制：样式封装于 shadow DOM、不适合 SSR、插槽立即渲染、需 polyfill、上下文不能跨自定义元素、`on` 前缀属性被当作事件。

---

# <a id="doc-07-misc-05-browser-support"></a>浏览器支持（Browser support）

下表显示了 Svelte 预期可运行的最低浏览器版本，依据 Svelte 内部代码使用的浏览器 API 推导。

@include .generated/browser-support.md

此表只涵盖 Svelte 本身，不包括 [SvelteKit](/docs/kit)、其他 Svelte 库或你自己的代码。

## 例外

少数 Svelte 特性要求更高的最低浏览器版本。只有当你使用这些特定特性时，才需要考虑下表。

@include .generated/browser-support-features.md

## 核心要点总结

- 浏览器支持表基于 Svelte 内部使用的浏览器 API 推导最低版本。
- 表格仅覆盖 Svelte 本身，不含 SvelteKit、第三方库或用户代码。
- 部分特性有更高的最低版本要求，见特性例外表。

---

# <a id="doc-07-misc-06-v4-migration-guide"></a>Svelte 4 迁移指南

本迁移指南概述了如何从 Svelte 3 迁移到版本 4。每项变更的更多细节请参阅链接的 PR。可以使用迁移脚本自动完成其中部分迁移：`npx svelte-migrate@latest svelte-4`

如果你是一名库作者，请考虑是只支持 Svelte 4，还是也能同时支持 Svelte 3。由于大多数破坏性变更影响的人数不多，同时支持很可能比较容易做到。另外别忘了更新 `peerDependencies` 中的版本范围。

## 最低版本要求

- 升级到 Node 16 或更高版本，不再支持更早的版本。（[#8566](https://github.com/sveltejs/svelte/issues/8566)）
- 如果使用 SvelteKit，请升级到 1.20.4 或更高版本（[sveltejs/kit#10172](https://github.com/sveltejs/kit/pull/10172)）
- 如果在没有 SvelteKit 的情况下使用 Vite，请升级到 `vite-plugin-svelte` 2.4.1 或更高版本（[#8516](https://github.com/sveltejs/svelte/issues/8516)）
- 如果使用 webpack，请升级到 webpack 5 或更高版本，以及 `svelte-loader` 3.1.8 或更高版本。不再支持更早的版本。（[#8515](https://github.com/sveltejs/svelte/issues/8515)、[198dbcf](https://github.com/sveltejs/svelte/commit/198dbcf)）
- 如果使用 Rollup，请升级到 `rollup-plugin-svelte` 7.1.5 或更高版本（[198dbcf](https://github.com/sveltejs/svelte/commit/198dbcf)）
- 如果使用 TypeScript，请升级到 TypeScript 5 或更高版本。更低版本可能仍然可用，但不保证。（[#8488](https://github.com/sveltejs/svelte/issues/8488)）

## 打包工具的浏览器条件

现在，打包工具在为浏览器构建前端包时必须指定 `browser` 条件。SvelteKit 和 Vite 会自动为你处理这一点。如果使用其他工具，你可能会发现 `onMount` 等生命周期回调不再被调用，此时需要更新模块解析配置。

- 对于 Rollup，可在 `@rollup/plugin-node-resolve` 插件中通过设置 `browser: true` 选项实现。更多细节请参阅 [`rollup-plugin-svelte`](https://github.com/sveltejs/rollup-plugin-svelte/#usage) 文档
- 对于 webpack，可在 `conditionNames` 数组中添加 `"browser"`。如果你设置了 `alias` 配置，可能也需要更新它。更多细节请参阅 [`svelte-loader`](https://github.com/sveltejs/svelte-loader#usage) 文档

([#8516](https://github.com/sveltejs/svelte/issues/8516))

## 移除与 CJS 相关的输出

Svelte 不再支持编译器输出的 CommonJS（CJS）格式，同时移除了 `svelte/register` 钩子和 CJS 运行时版本。如果你必须继续使用 CJS 输出格式，可以考虑在构建后步骤中用打包工具把 Svelte 的 ESM 输出转换为 CJS。（[#8613](https://github.com/sveltejs/svelte/issues/8613)）


## Svelte 函数更严格的类型

`createEventDispatcher`、`Action`、`ActionReturn` 和 `onMount` 现在有了更严格的类型：

- `createEventDispatcher` 现在支持指定载荷是可选、必需还是不存在，并会相应检查调用处（[#7224](https://github.com/sveltejs/svelte/issues/7224)）

```ts
// @errors: 2554 2345
import { createEventDispatcher } from 'svelte';

const dispatch = createEventDispatcher<{
	optional: number | null;
	required: string;
	noArgument: null;
}>();

// Svelte version 3:
dispatch('optional');
dispatch('required'); // I can still omit the detail argument
dispatch('noArgument', 'surprise'); // I can still add a detail argument

// Svelte version 4 using TypeScript strict mode:
dispatch('optional');
dispatch('required'); // error, missing argument
dispatch('noArgument', 'surprise'); // error, cannot pass an argument
```

- `Action` 和 `ActionReturn` 的参数类型现在默认为 `undefined`。这意味着如果你想指明某个动作接收参数，就需要为泛型指定类型。迁移脚本会自动为你处理这一点（[#7442](https://github.com/sveltejs/svelte/pull/7442)）

```ts
// @noErrors
---const action: Action = (node, params) => { ... } // this is now an error if you use params in any way---
+++const action: Action<HTMLElement, string> = (node, params) => { ... } // params is of type string+++
```

- 如果你从 `onMount` 中异步返回函数，现在会出现类型错误，因为这很可能是代码中的缺陷：你原本期望回调在销毁时被调用，但只有同步返回的函数才会如此（[#8136](https://github.com/sveltejs/svelte/issues/8136)）

```js
// @noErrors
// Example where this change reveals an actual bug
onMount(
---	// someCleanup() not called because function handed to onMount is async
	async () => {
		const something = await foo();---
+++	// someCleanup() is called because function handed to onMount is sync
	() => {
		foo().then(something => {...});
		// ...
		return () => someCleanup();
	}
);
```

## 使用 Svelte 创建自定义元素

使用 Svelte 创建自定义元素的方式经过彻底改造并显著改进。`tag` 选项已被弃用，取而代之的是新的 `customElement` 选项：

```svelte
---<svelte:options tag="my-component" />---
+++<svelte:options customElement="my-component" />+++
```

此项变更是为了让高级使用场景拥有[更多可配置性](custom-elements#Component-options)。迁移脚本会自动调整你的代码。属性更新的时机也略有变化。（[#8457](https://github.com/sveltejs/svelte/issues/8457)）


## SvelteComponentTyped 已弃用

`SvelteComponentTyped` 已被弃用，因为 `SvelteComponent` 现在具备它的全部类型能力。请把所有 `SvelteComponentTyped` 替换为 `SvelteComponent`。

```js
---import { SvelteComponentTyped } from 'svelte';---
+++import { SvelteComponent } from 'svelte';+++

---export class Foo extends SvelteComponentTyped<{ aProp: string }> {}---
+++export class Foo extends SvelteComponent<{ aProp: string }> {}+++
```

如果你之前把 `SvelteComponent` 用作组件实例类型，现在可能会看到一个不太直观的类型错误。把 `: typeof SvelteComponent` 改为 `: typeof SvelteComponent<any>` 即可解决。

```svelte
<script>
	import ComponentA from './ComponentA.svelte';
	import ComponentB from './ComponentB.svelte';
	import { SvelteComponent } from 'svelte';

	let component: typeof SvelteComponent+++<any>+++;

	function choseRandomly() {
		component = Math.random() > 0.5 ? ComponentA : ComponentB;
	}
</script>

<button on:click={choseRandomly}>random</button>
<svelte:element this={component} />
```

迁移脚本会自动为你完成这两项改动。（[#8512](https://github.com/sveltejs/svelte/issues/8512)）

## 过渡默认是局部的

现在过渡默认成为局部的，以避免页面导航时的困惑。“局部”是指：如果某个过渡位于嵌套的控制流块（`each/if/await/key`）内，而创建或销毁的是它上方某个块、并非它的直接父块，那么该过渡不会播放。在下面的示例中，`slide` 入场动画只在 `success` 从 `false` 变为 `true` 时播放，而在 `show` 从 `false` 变为 `true` 时_不会_播放：

```svelte
{#if show}
	...
	{#if success}
		<p in:slide>Success</p>
	{/each}
{/if}
```

|  |  |
| --- | --- |
要让过渡成为全局的，请添加 `|global` 修饰符——这样当上方_任何_控制流块被创建或销毁时，过渡都会播放。迁移脚本会自动为你处理这一点。（[#6686](https://github.com/sveltejs/svelte/issues/6686)）

## 默认插槽绑定

默认插槽绑定不再暴露给具名插槽，反之亦然：

```svelte
<script>
	import Nested from './Nested.svelte';
</script>

<Nested let:count>
	<p>
		count in default slot — is available: {count}
	</p>
	<p slot="bar">
		count in bar slot — is not available: {count}
	</p>
</Nested>
```

这让插槽绑定更加一致，因为例如当默认插槽来自列表而具名插槽不是时，原行为是未定义的。（[#6049](https://github.com/sveltejs/svelte/issues/6049)）


## 预处理器

预处理器的应用顺序发生了变化。现在预处理器按顺序执行，在同一组内，顺序为标记、脚本、样式。

```js
// @errors: 2304
import { preprocess } from 'svelte/compiler';

const { code } = await preprocess(
	source,
	[
		{
			markup: () => {
				console.log('markup-1');
			},
			script: () => {
				console.log('script-1');
			},
			style: () => {
				console.log('style-1');
			}
		},
		{
			markup: () => {
				console.log('markup-2');
			},
			script: () => {
				console.log('script-2');
			},
			style: () => {
				console.log('style-2');
			}
		}
	],
	{
		filename: 'App.svelte'
	}
);

// Svelte 3 logs:
// markup-1
// markup-2
// script-1
// script-2
// style-1
// style-2

// Svelte 4 logs:
// markup-1
// script-1
// style-1
// markup-2
// script-2
// style-2
```

例如，如果你使用 `MDsveX`，这可能会对你产生影响——此时应确保它位于任何脚本或样式预处理器之前。

```js
// @noErrors
preprocess: [
---	vitePreprocess(),
	mdsvex(mdsvexConfig)---
+++	mdsvex(mdsvexConfig),
	vitePreprocess()+++
]
```

每个预处理器还必须有名称。（[#8618](https://github.com/sveltejs/svelte/issues/8618)）

## 新的 eslint 包

`eslint-plugin-svelte3` 已弃用。它可能仍可用于 Svelte 4，但我们不作保证。建议切换到新包 [eslint-plugin-svelte](https://github.com/sveltejs/eslint-plugin-svelte)。迁移说明请参阅[这篇 GitHub 帖子](https://github.com/sveltejs/kit/issues/10242#issuecomment-1610798405)。另外，你也可以用 `npm create svelte@latest` 创建新项目，选择 eslint（以及可能的 TypeScript）选项，然后把相关文件复制到现有项目中。


## 其他破坏性变更

- `inert` 属性现在会应用到正在退出的元素上，使辅助技术无法感知它们，并阻止交互。（[#8628](https://github.com/sveltejs/svelte/pull/8628)）
- 运行时现在使用 `classList.toggle(name, boolean)`，这在非常老的浏览器中可能无法工作。如果需要支持这些浏览器，请考虑使用[polyfill](https://github.com/eligrey/classList.js)。（[#8629](https://github.com/sveltejs/svelte/issues/8629)）
- 运行时现在使用 `CustomEvent` 构造器，这在非常老的浏览器中可能无法工作。如果需要支持这些浏览器，请考虑使用[polyfill](https://github.com/theftprevention/event-constructor-polyfill/tree/master)。（[#8775](https://github.com/sveltejs/svelte/pull/8775)）
- 过去使用 `svelte/store` 中的 `StartStopNotifier` 接口（该接口会传给 `writable` 等的创建函数）从头实现自定义 store 的人，现在除了 set 函数之外还必须传入一个更新函数。这对使用 store 或用现有 Svelte store 创建 store 的人没有影响。（[#6750](https://github.com/sveltejs/svelte/issues/6750)）
- 现在 `derived` 遇到传给它的 store 为假值时都会抛出错误。（[#7947](https://github.com/sveltejs/svelte/issues/7947)）
- `svelte/internal` 的类型定义已被移除，以进一步阻止使用这些并非公共 API 的内部方法。其中大多数很可能在 Svelte 5 中发生变化
- DOM 节点的移除现在会批量处理，这会轻微改变其顺序；如果你在这些元素上使用 `MutationObserver`，可能会影响事件触发顺序（[#8763](https://github.com/sveltejs/svelte/pull/8763)）
- 如果你之前通过 `svelte.JSX` 命名空间增强全局类型，现在需要迁移为使用 `svelteHTML` 命名空间。类似地，如果你曾使用 `svelte.JSX` 命名空间中的类型定义，则需要改用 `svelte/elements` 中的类型。更多操作信息请见[这里](https://github.com/sveltejs/language-tools/blob/master/docs/preprocessors/typescript.md#im-getting-deprecation-warnings-for-sveltejsx--i-want-to-migrate-to-the-new-typings)

## 核心要点总结

- 升级到 Node 16+、TS 5+ 及相关构建工具的新版本。
- 打包工具需指定 `browser` 条件，CJS 输出与 `svelte/register` 已移除。
- `createEventDispatcher`、`Action`、`onMount` 的类型检查更严格。
- 自定义元素改用 `customElement` 选项；`SvelteComponentTyped` 由 `SvelteComponent` 取代。
|  |  |
| --- | --- |
- 过渡默认局部，需全局时加 `|global`；插槽绑定不再跨默认/具名插槽共享。
- 预处理器按标记、脚本、样式的顺序执行，且每个预处理器必须有名称。

---

# <a id="doc-07-misc-07-v5-migration-guide"></a> Svelte 5 迁移指南

版本 5 带来了彻底重构的语法和响应性系统。虽然乍看之下可能很不一样，但你很快就会发现许多相似之处。本指南会详细介绍各项变化，并说明如何升级。同时，我们也会解释_为什么_要做这些改变。

你不必立刻迁移到新语法——Svelte 5 仍然支持旧的 Svelte 4 语法，你可以把使用新语法的组件与使用旧语法的组件混合搭配，反之亦然。我们预计很多人最初只需改动几行代码就能完成升级。此外还有一个[迁移脚本](#Migration-script)，可自动帮你完成许多步骤。

## 响应性语法变化

Svelte 5 的核心是全新的符文 API。符文本质上是向 Svelte 传达响应性信息的编译器指令。从语法上看，符文是以美元符号开头的函数。

### let → $state

在 Svelte 4 中，组件顶层的 `let` 声明是隐式响应式的。在 Svelte 5 中，一切更加显式：变量只有用 `$state` 符文创建时才是响应式的。让我们用 `$state` 包裹计数器，把它迁移到符文模式：

```svelte
<script>
	let count = +++$state(0)+++;
</script>
```

其他都不需要改。`count` 仍然是数字本身，你可以直接读写它，无须 `.value` 或 `getCount()` 这样的包装。

> [!DETAILS] 我们为什么这样做
> 顶层 `let` 隐式响应式很有效，但它意味着响应性受到限制——在其他任何地方声明的 `let` 都不是响应式的。这迫使你在把代码从组件顶层抽出来复用时改用 store。于是你不得不学习另一套完全不同的响应性模型，结果往往也不好用。由于 Svelte 5 的响应性更加显式，你可以在组件顶层之外继续使用同一套 API。前往[教程](/tutorial)了解更多。


### $: → $derived/$effect

在 Svelte 4 中，组件顶层的 `$:` 语句可以声明派生值，即完全由其他状态计算而来的状态。在 Svelte 5 中，这通过 `$derived` 符文实现：

```svelte
<script>
	let count = $state(0);
	---$:--- +++const+++ double = +++$derived(count * 2)+++;
</script>
```

和 `$state` 一样，其他都不需要改。`double` 仍然是数字本身，你可以直接读取它，无须 `.value` 或 `getDouble()` 这样的包装。

`$:` 语句也可以用来创建副作用。在 Svelte 5 中，这通过 `$effect` 符文实现：

```svelte
<script>
	let count = $state(0);

	---$:---+++$effect(() =>+++ {
		if (count > 5) {
			alert('Count is too high!');
		}
	}+++);+++
</script>
```

请注意，[`$effect` 的运行时机]($effect#Understanding-dependencies)与 `$:` 不同。

> [!DETAILS] 我们为什么这样做
> `$:` 是一个很棒的简写，很容易上手：你可以在大多数代码前加上 `$:`，它总能以某种方式工作。不过，代码越复杂，这种直觉性反而成了缺点，因为它不易推理。这段代码究竟是想创建派生值，还是副作用？有了 `$derived` 和 `$effect`，你需要提前多做一点决定（剧透：90% 的情况下你想要的是 `$derived`），但未来的你和团队中的其他成员会更容易理解代码。
>
>
> 此外还有一些难以察觉的坑：
> - `$:` 只在渲染前直接更新，这意味着在两次重新渲染之间你可能读到过期的值
> - `$:` 每个 tick 只运行一次，这意味着语句执行的次数可能比你想象的少
> - `$:` 的依赖通过静态分析确定。这在大多数情况下可行，但在重构时可能以微妙的方式失效，例如依赖被移入函数后不再可见
> - `$:` 语句的顺序也由依赖的静态分析决定。某些情况下可能出现并列，导致顺序错误，需要人工干预。重构导致部分依赖不再可见时，顺序也可能被破坏。
>
> 最后，它对 TypeScript 不友好（我们的编辑器工具不得不费些周折才能让它对 TypeScript 有效），这阻碍了 Svelte 的响应性模型真正通用化。
>
> `$derived` 和 `$effect` 通过以下方式解决了所有这些问题：
>
> - 始终返回最新值
> - 按需运行直到状态稳定
> - 在运行时确定依赖，因此不受重构影响
> - 按需执行依赖，因此不受顺序问题影响
> - 对 TypeScript 友好


### export let → $props

在 Svelte 4 中，组件属性使用 `export let` 声明，每个属性对应一条声明。在 Svelte 5 中，所有属性都通过 `$props` 符文以解构方式声明：

```svelte
<script>
	---export let optional = 'unset';---
	---export let required;---
	+++let { optional = 'unset', required } = $props();+++
</script>
```

在多种情况下，声明属性会变得不像写几条 `export let` 那么直接：

 - 你想重命名属性，例如名称是保留标识符（如 `class`）
 - 你事先不知道还会传入哪些其他属性
 - 你想把所有属性转发给另一个组件

在 Svelte 4 中，所有这些情况都需要特殊语法：

 - 重命名：`export { klass as class}`
 - 其他属性：`$$restProps`
 - 所有属性：`$$props`

在 Svelte 5 中，`$props` 符文让这些需求变得直接，无须任何 Svelte 特有的额外语法：

 - 重命名：使用属性重命名 `let { class: klass } = $props();`
 - 其他属性：使用展开语法 `let { foo, bar, ...rest } = $props();`
 - 所有属性：不解构 `let props = $props();`

```svelte
<script>
	---let klass = '';---
	---export { klass as class};---
	+++let { class: klass, ...rest } = $props();+++
</script>
<button class={klass} {...---$$restProps---+++rest+++}>click me</button>
```

> [!DETAILS] 我们为什么这样做
> `export let` 是较有争议 API 决策之一，围绕属性究竟应该视为被 `export` 还是被 `import` 有很多争论。`$props` 没有这个问题。它也与其他符文保持一致，整体思路可以概括为“Svelte 中所有与响应性相关的特殊机制都是符文”。
>
> `export let` 还有许多限制，需要额外的 API 来弥补，如上所示。`$props` 把这些统一到一个语法概念中，并且大量借鉴了普通的 JavaScript 解构语法。

<a id="Event-changes"></a>
## 事件变化

Svelte 5 对事件处理器做了改造。在 Svelte 4 中，我们用 `on:` 指令给元素附加事件监听器；在 Svelte 5 中，它们和其他属性一样（换句话说——去掉冒号）：

```svelte
<script>
	let count = $state(0);
</script>

<button on---:---click={() => count++}>
	clicks: {count}
</button>
```

由于它们只是普通属性，你可以使用常规简写语法……

```svelte
<script>
	let count = $state(0);

	function onclick() {
		count++;
	}
</script>

<button {onclick}>
	clicks: {count}
</button>
```

……不过在使用具名事件处理器函数时，通常最好使用更具描述性的名字。


### 组件事件

在 Svelte 4 中，组件可以通过 `createEventDispatcher` 创建分发器来发出事件。

该函数在 Svelte 5 中已弃用。组件应当改为接收_回调属性_——也就是说，你把函数作为属性传给这些组件：

```svelte
<!--- file: App.svelte --->
<script>
	import Pump from './Pump.svelte';

	let size = $state(15);
	let burst = $state(false);

	function reset() {
		size = 15;
		burst = false;
	}
</script>

<Pump
	---on:---inflate={(power) => {
		size += power---.detail---;
		if (size > 75) burst = true;
	}}
	---on:---deflate={(power) => {
		if (size > 0) size -= power---.detail---;
	}}
/>

{#if burst}
	<button onclick={reset}>new balloon</button>
	<span class="boom">💥</span>
{:else}
	<span class="balloon" style="scale: {0.01 * size}">
		🎈
	</span>
{/if}
```

```svelte
<!--- file: Pump.svelte --->
<script>
	---import { createEventDispatcher } from 'svelte';---
	---const dispatch = createEventDispatcher();---

	+++let { inflate, deflate } = $props();+++
	let power = $state(5);
</script>

<button onclick={() => ---dispatch('inflate', power)---+++inflate(power)+++}>
	inflate
</button>
<button onclick={() => ---dispatch('deflate', power)---+++deflate(power)+++}>
	deflate
</button>
<button onclick={() => power--}>-</button>
Pump power: {power}
<button onclick={() => power++}>+</button>
```

### 事件冒泡

过去用 `<button on:click>` 把事件从元素“转发”到组件，现在组件应当接收一个 `onclick` 回调属性：

```svelte
<script>
	+++let { onclick } = $props();+++
</script>

<button ---on:click--- +++{onclick}+++>
	click me
</button>
```

注意，这也意味着你可以把事件处理器与其他属性一起“展开”到元素上，而不必烦琐地逐个转发事件：

```svelte
<script>
	let props = $props();
</script>

<button ---{...$$props} on:click on:keydown on:all_the_other_stuff--- +++{...props}+++>
	click me
</button>
```


### 事件修饰符

在 Svelte 4 中，你可以给处理器添加事件修饰符：

```svelte
<button on:click|once|preventDefault={handler}>...</button>
```

修饰符是 `on:` 特有的，因此不适用于现代事件处理器。更可取的做法是在处理器内部直接调用 `event.preventDefault()` 之类的方法，这样所有逻辑都集中在一处，而不是分散在处理器和修饰符之间。

由于事件处理器只是函数，你可以按需创建自己的包装函数：

```svelte
<script>
	function once(fn) {
		return function (event) {
			if (fn) fn.call(this, event);
			fn = null;
		};
	}

	function preventDefault(fn) {
		return function (event) {
			event.preventDefault();
			fn.call(this, event);
		};
	}
</script>

<button onclick={once(preventDefault(handler))}>...</button>
```

有三个修饰符——`capture`、`passive` 和 `nonpassive`——无法用包装函数表达，因为它们需要在绑定事件处理器时应用，而不是在运行时应用。

对于 `capture`，我们把修饰符加到事件名上：

```svelte
<button onclickcapture={...}>...</button>
```

而改变事件处理器的 [`passive`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#using_passive_listeners) 选项并不是可以轻率决定的事。如果你确实有用例——很可能没有！——就需要使用动作（action）自行应用事件处理器。


### 多个事件处理器

在 Svelte 4 中，下面这样是可以的：

```svelte
<button on:click={one} on:click={two}>...</button>
```

元素上不允许出现重复的属性/特性（现在也包括事件处理器）。请改成这样：

```svelte
<button
	onclick={(e) => {
		one(e);
		two(e);
	}}
>
	...
</button>
```

展开属性时，本地事件处理器必须放在展开_之后_，否则可能被覆盖：

```svelte
<button
	{...props}
	onclick={(e) => {
		doStuff(e);
		props.onclick?.(e);
	}}
>
	...
</button>
```

> [!DETAILS] 我们为什么这样做
> `createEventDispatcher` 总显得有些样板化：
>
> - 导入该函数
> - 调用该函数以获得一个分发函数
> - 用字符串和可能的载荷调用该分发函数
> - 在另一端通过 `.detail` 属性取出载荷，因为事件始终是 `CustomEvent`
>
> 使用组件回调属性一直都是可行的，但由于当时必须用 `on:` 监听 DOM 事件，为保持语法一致性，组件事件使用 `createEventDispatcher` 是合理的。现在我们有了事件属性（`onclick`），情况反了过来：回调属性才是更合理的选择。
>
> 移除事件修饰符可以说让喜欢简写语法的人觉得退步了。鉴于它们使用频率不高，我们取舍之下选择了更小的 API 表面积和更强的显式性。修饰符也不一致，因为其中大多数只能用于 DOM 元素。
>
> 同一事件的多个监听器也不再可能，不过这本来就算某种反模式，因为它妨碍可读性：属性很多时，除非两个处理器紧挨着，否则很难发现它们。它还会让人误以为两个处理器彼此独立，而实际上 `one` 里的 `event.stopImmediatePropagation()` 会阻止 `two` 被调用。
>
> 通过弃用 `createEventDispatcher` 和 `on:` 指令、改用回调属性与普通的元素属性，我们：
>
> - 降低了 Svelte 的学习曲线
> - 消除了样板代码，尤其是 `createEventDispatcher` 相关的样板
> - 避免为可能根本没有监听器的事件创建 `CustomEvent` 对象的开销
> - 增加了展开事件处理器的能力
> - 增加了获知组件提供了哪些事件处理器的能力
> - 增加了表达某个事件处理器是必需还是可选的能力
> - 提升了类型安全性（此前 Svelte 实际上无法保证组件不会发出某个特定事件）

## 用代码片段替代插槽

在 Svelte 4 中，内容可以通过插槽传给组件。Svelte 5 用代码片段（snippet）取代它们，后者更强大、更灵活，因此插槽在 Svelte 5 中已被弃用。

不过插槽仍然可用，你也可以把代码片段传给使用插槽的组件：

```svelte
<!--- file: Child.svelte --->
<slot />
<hr />
<slot name="foo" message="hello" />
```

```svelte
<!--- file: Parent.svelte --->
<script>
	import Child from './Child.svelte';
</script>

<Child>
	default child content

	{#snippet foo({ message })}
		message from child: {message}
	{/snippet}
</Child>
```

（反过来不行——你不能把插槽内容传给使用 [`{@render ...}`](/docs/svelte/@render) 标签的组件。）

使用自定义元素时，仍应像以前一样使用 `<slot />`。未来某个版本中，当 Svelte 移除其内部版本的插槽时，这些插槽会被原样保留，也就是说输出一个普通的 DOM 标签，而不是对它进行转换。

### 默认内容

在 Svelte 4 中，向子组件传递一段 UI 最简单的方式是使用 `<slot />`。在 Svelte 5 中，改用 `children` 属性，并通过 `{@render children()}` 显示：

```svelte
<script>
	+++let { children } = $props();+++
</script>

---<slot />---
+++{@render children?.()}+++
```

### 多个内容占位符

如果你需要多个 UI 占位符，过去必须使用具名插槽。在 Svelte 5 中改用属性即可，名字随意，再用 `{@render ...}` 渲染：

```svelte
<script>
	+++let { header, main, footer } = $props();+++
</script>

<header>
	---<slot name="header" />---
	+++{@render header()}+++
</header>

<main>
	---<slot name="main" />---
	+++{@render main()}+++
</main>

<footer>
	---<slot name="footer" />---
	+++{@render footer()}+++
</footer>
```


### 把数据传回上层

在 Svelte 4 中，你会把数据传给 `<slot />`，然后在父组件中用 `let:` 取出。在 Svelte 5 中，这项职责由代码片段承担：

```svelte
<!--- file: App.svelte --->
<script>
	import List from './List.svelte';
</script>

<List items={['one', 'two', 'three']} ---let:item--->
	+++{#snippet item(text)}+++
		<span>{text}</span>
	+++{/snippet}+++
	---<span slot="empty">No items yet</span>---
	+++{#snippet empty()}
		<span>No items yet</span>
	{/snippet}+++
</List>
```

```svelte
<!--- file: List.svelte --->
<script>
	let { items, +++item, empty+++ } = $props();
</script>

{#if items.length}
	<ul>
		{#each items as entry}
			<li>
				---<slot item={entry} />---
				+++{@render item(entry)}+++
			</li>
		{/each}
	</ul>
{:else}
	---<slot name="empty" />---
	+++{@render empty?.()}+++
{/if}
```

> [!DETAILS] 我们为什么这样做
> 插槽很容易上手，但用例越高级，语法就越复杂、越令人困惑：
>
> - `let:` 语法让很多人困惑，因为它_创建_变量，而其他所有 `:` 指令都是_接收_变量
> - 用 `let:` 声明的变量作用域不清晰。在上面的例子中，看起来似乎可以在 `empty` 插槽里使用 `item` 插槽属性，但事实并非如此
> - 具名插槽必须通过 `slot` 属性应用到元素上。有时你并不想创建元素，于是我们不得不加入 `<svelte:fragment>` API
> - 具名插槽也可以应用到组件上，这会改变 `let:` 指令的可用位置（时至今日，我们这些维护者常常也搞不清规则是哪一种）
>
> 代码片段通过更高的可读性和清晰度解决了所有这些问题。同时它们更强大，因为你可以定义能在_任意位置_渲染的 UI 片段，而不只是把它们作为属性传给组件。

<a id="Migration-script"></a>
## 迁移脚本

现在你应该对迁移前后的对应关系、旧语法与新语法的关联有了相当清晰的认识。你可能也注意到，很多迁移其实是纯技术性且重复的——这种事你不会想手动去做。

我们也是这么想的，因此我们提供了一个迁移脚本来完成大部分迁移工作。你可以用 `npx sv migrate svelte-5` 升级项目。它会做以下事情：

 - 更新 `package.json` 中的核心依赖
 - 迁移到符文（`let` → `$state` 等）
 - 把 DOM 元素迁移到事件属性（`on:click` → `onclick`）
 - 把插槽创建迁移到渲染标签（`<slot />` → `{@render children()}`）
 - 把插槽用法迁移到代码片段（`<div slot="x">...</div>` → `{#snippet x()}<div>...</div>{/snippet}`）
 - 迁移明显的组件创建写法（`new Component(...)` → `mount(Component, ...)`）

你也可以在 VS Code 中通过 `Migrate Component to Svelte 5 Syntax` 命令迁移单个组件，或在我们的 Playground 中通过 `Migrate` 按钮迁移。

并非所有内容都能自动迁移，某些迁移之后还需要人工清理。以下各节会详细介绍这些内容。

### run

你可能会看到迁移脚本把某些 `$:` 语句转换成从 `svelte/legacy` 导入的 `run` 函数。这发生在迁移脚本无法可靠地将该语句迁成 `$derived`，并判断它是副作用的时候。某些情况下这种判断可能是错的，最好改成 `$derived`。另一些情况下判断是对的，但由于 `$:` 语句也会在服务端运行而 `$effect` 不会，直接转换并不安全。因此 `run` 被作为权宜之计。`run` 模仿了 `$:` 的大部分特性：在服务端运行一次，在客户端则作为 `$effect.pre` 运行（`$effect.pre` 在变更应用到 DOM _之前_运行；多数情况下你可能更想用 `$effect`）。

```svelte
<script>
	---import { run } from 'svelte/legacy';---
	---run(() => {---
	+++$effect(() => {+++
		// some side effect code
	})
</script>
```

### 事件修饰符

|  |  |
| --- | --- |
事件修饰符不适用于事件属性（例如不能写 `onclick|preventDefault={...}`）。因此，在把事件指令迁移到事件属性时，我们需要用函数来替代这些修饰符。它们从 `svelte/legacy` 导入，应逐步弃用，改用例如直接调用 `event.preventDefault()` 的写法。

```svelte
<script>
	---import { preventDefault } from 'svelte/legacy';---
</script>

<button
	onclick={---preventDefault---((event) => {
		+++event.preventDefault();+++
		// ...
	})}
>
	click me
</button>
```

### 无法自动迁移的内容

迁移脚本不会转换 `createEventDispatcher`。你需要手动调整这些部分。它之所以不这么做，是因为风险太高：转换可能导致组件使用者那里的代码失效，而迁移脚本无法发现这些使用者。

迁移脚本不会转换 `beforeUpdate/afterUpdate`。它之所以不这么做，是因为无法确定代码的真实意图。经验法则是，通常可以用 `$effect.pre`（与 `beforeUpdate` 同时运行）和 `tick`（从 `svelte` 导入，可等待变更应用到 DOM 后再执行一些工作）的组合。


## 组件不再是类

在 Svelte 3 和 4 中，组件是类。在 Svelte 5 中它们是函数，实例化方式也随之改变。如果你需要手动实例化组件，应改用从 `svelte` 导入的 `mount` 或 `hydrate`。如果你在使用 SvelteKit 时看到此错误，请先尝试升级到最新版 SvelteKit，它已加入对 Svelte 5 的支持。如果你在不使用 SvelteKit 的情况下使用 Svelte，通常会有一个 `main.js`（或类似文件）需要调整：

```js
+++import { mount } from 'svelte';+++
import App from './App.svelte'

---const app = new App({ target: document.getElementById("app") });---
+++const app = mount(App, { target: document.getElementById("app") });+++

export default app;
```

`mount` 和 `hydrate` 的 API 完全相同。区别在于 `hydrate` 会接收目标内部由 Svelte 服务端渲染的 HTML 并对其进行水合。两者都返回一个包含组件导出内容的对象，以及可能存在的属性访问器（如果使用 `accessors: true` 编译）。它们不再带有你可能从类组件 API 中熟悉的 `$on`、`$set` 和 `$destroy` 方法。以下是它们的替代方案：

对于 `$on`，不再监听事件，而是通过 options 参数的 `events` 属性传入：

```js
+++import { mount } from 'svelte';+++
import App from './App.svelte'

---const app = new App({ target: document.getElementById("app") });
app.$on('event', callback);---
+++const app = mount(App, { target: document.getElementById("app"), events: { event: callback } });+++
```

> [!NOTE] 注意，不建议使用 `events`——请改为[使用回调](#Event-changes)

对于 `$set`，改用 `$state` 创建一个响应式属性对象并操作它。如果你是在 `.js` 或 `.ts` 文件中这样做，请把扩展名调整为包含 `.svelte`，即 `.svelte.js` 或 `.svelte.ts`。

```js
+++import { mount } from 'svelte';+++
import App from './App.svelte'

---const app = new App({ target: document.getElementById("app"), props: { foo: 'bar' } });
app.$set({ foo: 'baz' });---
+++const props = $state({ foo: 'bar' });
const app = mount(App, { target: document.getElementById("app"), props });
props.foo = 'baz';+++
```

对于 `$destroy`，改用 `unmount`。

```js
+++import { mount, unmount } from 'svelte';+++
import App from './App.svelte'

---const app = new App({ target: document.getElementById("app"), props: { foo: 'bar' } });
app.$destroy();---
+++const app = mount(App, { target: document.getElementById("app") });
unmount(app);+++
```

作为权宜之计，你也可以使用从 `svelte/legacy` 导入的 `createClassComponent` 或 `asClassComponent`，在实例化后保持 Svelte 4 中熟悉的 API。

```js
+++import { createClassComponent } from 'svelte/legacy';+++
import App from './App.svelte'

---const app = new App({ target: document.getElementById("app") });---
+++const app = createClassComponent({ component: App, target: document.getElementById("app") });+++

export default app;
```

如果这个组件不在你的控制之下，可以使用 `compatibility.componentApi` 编译器选项自动应用向后兼容，这样使用 `new Component(...)` 的代码无须调整也能继续工作（注意，这会给每个组件增加一点开销）。这也会为你通过 `bind:this` 获得的每个组件实例添加 `$set` 和 `$on` 方法。

```js
/// svelte.config.js
export default {
	compilerOptions: {
		compatibility: {
			componentApi: 4
		}
	}
};
```

注意，`mount` 和 `hydrate` _不是_同步的，因此在函数返回时，`onMount` 之类的方法可能尚未调用，待处理的 Promise 块也还没渲染（因为 `#await` 会等待一个微任务，以应对可能立即兑现的 Promise）。如果你需要这种保证，请在调用 `mount/hydrate` 之后调用 `flushSync`（从 `'svelte'` 导入）。

### 服务端 API 变化

类似地，为服务端渲染编译的组件不再有 `render` 方法。请把函数传给 `svelte/server` 中的 `render`：

```js
+++import { render } from 'svelte/server';+++
import App from './App.svelte';

---const { html, head } = App.render({ props: { message: 'hello' }});---
+++const { html, head } = render(App, { props: { message: 'hello' }});+++
```

在 Svelte 4 中，把组件渲染成字符串还会返回所有组件的 CSS。在 Svelte 5 中，默认情况下不再如此，因为大多数时候你使用的工具链会通过其他方式处理它（如 SvelteKit）。如果你需要 `render` 返回 CSS，可以把 `css` 编译器选项设为 `'injected'`，它会在 `head` 中添加 `<style>` 元素。

### 组件类型变化

从类到函数的改变也体现在类型上：`SvelteComponent`（Svelte 4 的基类）已弃用，取而代之的是新的 `Component` 类型，它定义了 Svelte 组件的函数形态。要在 `d.ts` 文件中手动定义组件形态：

```ts
import type { Component } from 'svelte';
export declare const MyComponent: Component<{
	foo: string;
}>;
```

要声明需要某个类型的组件：

```js
import { ComponentA, ComponentB } from 'component-library';
---import type { SvelteComponent } from 'svelte';---
+++import type { Component } from 'svelte';+++

---let C: typeof SvelteComponent<{ foo: string }> = $state(---
+++let C: Component<{ foo: string }> = $state(+++
	Math.random() ? ComponentA : ComponentB
);
```

`ComponentEvents` 和 `ComponentType` 这两个工具类型也已弃用。`ComponentEvents` 已无必要，因为事件现在定义为回调属性；`ComponentType` 也已无必要，因为新的 `Component` 类型本身就是组件类型（也就是说，`ComponentType<SvelteComponent<{ prop: string }>>` 等价于 `Component<{ prop: string }>`）。

### bind:this 变化

由于组件不再是类，使用 `bind:this` 不再返回带有 `$set`、`$on` 和 `$destroy` 方法的类实例。它只返回实例的导出内容（`export function/const`），以及在使用 `accessors` 选项时为每个属性提供的 getter/setter 对。

## 不再需要 `<svelte:component>`

在 Svelte 4 中，组件是_静态的_：如果你渲染 `<Thing>`，而 `Thing` 的值发生变化，[什么都不会发生](/playground/7f1fa24f0ab44c1089dcbb03568f8dfa?version=4.2.18)。要让它动态化，你必须使用 `<svelte:component>`。

在 Svelte 5 中不再如此：

```svelte
<script>
	import A from './A.svelte';
	import B from './B.svelte';

	let Thing = $state();
</script>

<select bind:value={Thing}>
	<option value={A}>A</option>
	<option value={B}>B</option>
</select>

<!-- these are equivalent -->
<Thing />
<svelte:component this={Thing} />
```
迁移时请记住，组件名应首字母大写（`Thing`），以便与元素区分，除非使用点表示法。

### 点表示法表示组件

在 Svelte 4 中，`<foo.bar>` 会创建一个标签名为 `"foo.bar"` 的元素。在 Svelte 5 中，`foo.bar` 被视为组件。这在 `each` 块中尤其有用：

```svelte
{#each items as item}
	<item.component {...item.props} />
{/each}
```

## 空白处理发生变化

过去，Svelte 使用非常复杂的算法来决定是否保留空白。Svelte 5 简化了这一规则，让开发者更容易理解。规则如下：

 - 节点之间的空白会被折叠为一个空白
 - 标签开头和结尾的空白会被完全移除

   这一新行为与原生 HTML 渲染略有不同。例如 `<p>foo<span> - bar</span></p>` 会渲染为：
- HTML 中：`foo - bar`
- Svelte 5 中：`foo- bar`
  - `foo- bar` in Svelte 5

   你可以通过把空格移到 `<span>` 外部来补回缺失的空格……

  ```svelte
  <p>foo <span>- bar</span></p>
  ```

   ……或者，如果出于样式原因需要，把它作为表达式包含进来：

  ```svelte
  <p>foo<span>{' '}- bar</span></p>
  ```

 - 某些例外情况仍然适用，例如保留 `pre` 标签内部的空白

和以前一样，你可以在编译器设置中或逐组件通过 `<svelte:options>` 设置 `preserveWhitespace` 选项来禁用空白裁剪。

## 需要现代浏览器

Svelte 5 需要现代浏览器（换句话说，不是 Internet Explorer），原因有多个：

 - 它使用了 [`Proxies`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
 - 带有 `clientWidth`/`clientHeight`/`offsetWidth`/`offsetHeight` 绑定的元素使用 [`ResizeObserver`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver)，而不是复杂的 `<iframe>` 技巧
 - `<input type="range" bind:value={...} />` 只使用 `input` 事件监听器，不再同时监听 `change` 事件作为回退

生成更庞大但兼容 IE 代码的 `legacy` 编译器选项已不复存在。

## 编译器选项变化

 - `css` 选项的 `false`/`true`（此前已弃用）和 `"none"` 值不再有效
 - `legacy` 选项被重新赋予用途
 - `hydratable` 选项已移除。现在 Svelte 组件始终可进行水合
 - `enableSourcemap` 选项已移除。现在始终生成 source map，工具可以选择忽略它
 - `tag` 选项已移除。请在组件内部使用 `<svelte:options customElement="tag-name" />`
 - `loopGuardTimeout`、`format`、`sveltePath`、`errorMode` 和 `varsReport` 选项已移除

## `children` 属性被保留

组件标签内的内容会变成一个名为 `children` 的代码片段属性。你不能再拥有同名的独立属性。

## 符文模式下的破坏性变化

某些破坏性变化只在组件进入符文模式后适用。

### 状态会被代理

用 `$state` 声明的对象和数组是深度响应的[代理](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)，而不是你传入的普通对象。第三方 API——以及一些内置 API 如 `structuredClone`——可能不接受代理，传入时会抛出错误或行为异常。

如果你需要把状态的普通静态副本传给这类 API，请使用 [`$state.snapshot`]($state#$state.snapshot)：

```js
let user = $state({ name: 'Ada' });

// fails, because `user` is a proxy rather than a plain object
structuredClone(user);

// works — snapshot returns a plain object
structuredClone($state.snapshot(user));
```

### 不允许绑定到组件导出

符文模式组件的导出不能被直接绑定。例如，在组件 `A` 中写 `export const foo = ...`，然后写 `<A bind:foo />` 会导致错误。请改用 `bind:this`——`<A bind:this={a} />`——再通过 `a.foo` 访问导出。这一变化让代码更容易理解，因为它强制在属性和导出之间保持清晰界限。

### 绑定必须用 `$bindable()` 显式定义

在 Svelte 4 语法中，每个属性（通过 `export let` 声明）都是可绑定的，也就是说你可以对它使用 `bind:`。在符文模式中，属性默认不可绑定：你需要用 `$bindable` 符文标记可绑定属性。

如果可绑定属性有默认值（例如 `let { foo = $bindable('bar') } = $props();`），那么在绑定它时必须传入非 `undefined` 的值。这避免了行为歧义——父子双方必须持有相同的值——并带来更好的性能（在 Svelte 4 中，默认值会被回写至父级，造成浪费的额外渲染周期）。


### `accessors` 选项被忽略

把 `accessors` 选项设为 `true` 会让组件属性可以直接在组件实例上访问。

```svelte
<svelte:options accessors={true} />

<script>
	// available via componentInstance.name
	export let name;
</script>
```

在符文模式中，属性永远无法在组件实例上访问。如果需要暴露它们，可以改用组件导出。

```svelte
<script>
	let { name } = $props();
	// available via componentInstance.getName()
	export const getName = () => name;
</script>
```

另外，如果实例化位置也在你的控制之下，你还可以在 `.js/.ts` 文件中使用符文：把扩展名调整为包含 `.svelte`，即 `.svelte.js` 或 `.svelte.ts`，然后使用 `$state`：

```js
+++import { mount } from 'svelte';+++
import App from './App.svelte'

---const app = new App({ target: document.getElementById("app"), props: { foo: 'bar' } });
app.foo = 'baz'---
+++const props = $state({ foo: 'bar' });
const app = mount(App, { target: document.getElementById("app"), props });
props.foo = 'baz';+++
```

### `immutable` 选项被忽略

设置 `immutable` 选项在符文模式中不起作用。这一概念已被 `$state` 及其变体的工作方式取代。

### 类不再“自动响应”

在 Svelte 4 中，如下写法会触发响应性：

```svelte
<script>
	let foo = new Foo();
</script>

<button on:click={() => (foo.value = 1)}>{foo.value}</button
>
```

这是因为 Svelte 编译器把对 `foo.value` 的赋值视为更新所有引用 `foo` 之处的指令。在 Svelte 5 中，响应性在运行时而非编译时确定，因此你应该把 `value` 定义为 `Foo` 类上的响应式 `$state` 字段。用 `$state(...)` 包裹 `new Foo()` 不会起作用——只有普通对象和数组才会被深度响应化。

### 触摸事件是被动的

使用 `ontouchstart` 和 `ontouchmove` 事件属性时，处理器是[被动的](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#using_passive_listeners)，以与浏览器默认行为保持一致。这让浏览器可以立即滚动文档，而无须等待查看事件处理器是否调用 `event.preventDefault()`，从而显著改善响应性。

在极少数确实需要阻止这些事件默认行为的情况下，应改用 [`on`](/docs/svelte/svelte-events#on)（例如在动作内部）。

### 属性/特性语法更严格

在 Svelte 4 中，复杂的属性值可以不加引号：

<!-- prettier-ignore -->
```svelte
<Component prop=this{is}valid />
```

这是一个容易踩坑的地方。在符文模式中，如果要拼接内容，必须用引号包裹值：

```svelte
<Component prop="this{is}valid" />
```

注意，如果单个表达式被引号包裹（如 `answer="{42}"`），Svelte 5 也会发出警告——在 Svelte 6 中，这会导致值被转换为字符串，而不是作为数字传入。

### HTML 结构更严格

在 Svelte 4 中，你可以写一些在服务端渲染时会被浏览器“修复”的 HTML。例如你可以这样写……

```svelte
<table>
	<tr>
		<td>hi</td>
	</tr>
</table>
```

……浏览器会自动插入一个 `<tbody>` 元素：

```svelte
<table>
	<tbody>
		<tr>
			<td>hi</td>
		</tr>
	</tbody>
</table>
```

Svelte 5 对 HTML 结构更严格，在浏览器会修复 DOM 的情况下会抛出编译错误。

## 其他破坏性变化

### `@const` 赋值校验更严格

不再允许对 `@const` 声明的解构部分赋值。此前允许这样做是一个疏漏。

### :is(...)、:has(...) 和 :where(...) 会被作用域化

过去 Svelte 不分析 `:is(...)`、`:has(...)` 和 `:where(...)` 内部的选择器，实际上把它们当作全局选择器。Svelte 5 会在当前组件的上下文中分析它们。因此，某些依赖这种处理的选择器现在可能被视为未使用。要解决此问题，请在 `:is(...)/:has(...)/:where(...)` 选择器内部使用 `:global(...)`。

使用 Tailwind 的 `@apply` 指令时，可添加 `:global` 选择器以保留使用 Tailwind 生成的 `:is(...)` 选择器的规则：

<!-- prettier-ignore -->
```css
main +++:global+++ {
	@apply bg-blue-100 dark:bg-blue-900;
}
```

### CSS 哈希位置不再确定

过去 Svelte 总是把 CSS 哈希放在最后。Svelte 5 不再保证这一点。只有当你[使用非常奇怪的 CSS 选择器](https://stackoverflow.com/questions/15670631/does-the-order-of-classes-listed-on-an-item-affect-the-css)时，这才会造成破坏。

### 作用域 CSS 使用 :where(...)

为避免不可预测的特异性变化带来的问题，作用域 CSS 选择器现在会在 `.svelte-xyz123` 旁同时使用 `:where(.svelte-xyz123)` 选择器修饰符（其中 `xyz123` 和以前一样是 `<style>` 内容的哈希）。更多细节请阅读[这里](https://github.com/sveltejs/svelte/pull/10443)。

如果你需要支持未实现 `:where` 的古老浏览器，可以手动修改输出的 CSS，但代价是不可预测的特异性变化：

```js
// @errors: 2552
css = css.replace(/:where\((.+?)\)/, '$1');
```

### 错误/警告代码已重命名

错误和警告代码已重命名。过去它们用连字符分隔单词，现在改用下划线（例如 foo-bar 变为 foo_bar）。此外，少量代码的表述也略有调整。

### 命名空间数量减少

可以传给编译器选项 `namespace` 的合法命名空间数量减少为 `html`（默认）、`mathml` 和 `svg`。

`foreign` 命名空间只对 Svelte Native 有用，我们计划在 5.x 的次要版本中以不同方式支持它。

### beforeUpdate/afterUpdate 变化

如果 `beforeUpdate` 修改了模板中引用的变量，它在初次渲染时不再运行两次。

父组件中的 `afterUpdate` 回调现在会在任何子组件的 `afterUpdate` 回调之后运行。

当组件包含 `<slot>` 且其内容被更新时，`beforeUpdate/afterUpdate` 不再运行。

这两个函数在符文模式中都被禁止使用——请改用 `$effect.pre(...)` 和 `$effect(...)`。

### `$:` 语句可以在 onMount 之前看到绑定值

在 Svelte 4 中，如果子组件在初始化期间设置了绑定属性（例如通过 `export let foo = true` 这样的默认值），父组件的 `$:` 语句只有在 `onMount` 运行后才能看到该值。在 Svelte 5 中，它们在 `onMount` 之前就能看到：

```svelte
<!--- file: App.svelte --->
<script>
	import { onMount } from 'svelte';
	import Child from './Child.svelte';

	let foo;

	onMount(() => {
		foo = false;
	});

	$: if (foo) {
		// runs in Svelte 5, but not in Svelte 4
		console.log('foo is true');
	}
</script>

<Child bind:foo />
```

```svelte
<!--- file: Child.svelte --->
<script>
	export let foo = true;
</script>
```

如果初始值应由父组件决定，请在声明处初始化（`let foo = false`），而不是在 `onMount` 中。

### `contenteditable` 行为变化

如果你有一个带相应绑定_并且_其中含有响应式值的 `contenteditable` 节点（例如 `<div contenteditable=true bind:textContent>count is {count}</div>`），那么该节点内的值不会因 `count` 的更新而更新，因为绑定会立即完全接管内容，只应通过它来更新。

### `oneventname` 属性不再接受字符串值

在 Svelte 4 中，可以把 HTML 元素上的事件属性指定为字符串：

```svelte
<button onclick="alert('hello')">...</button>
```

这种做法不推荐，在 Svelte 5 中也已不可能。因为 `onclick` 之类的属性已取代 `on:click` 成为添加事件处理器的机制。

### `null` 和 `undefined` 变成空字符串

在 Svelte 4 中，`null` 和 `undefined` 会被打印为对应的字符串。在 100 个案例中有 99 个你希望它变成空字符串，这也是大多数其他框架的做法。因此，在 Svelte 5 中，`null` 和 `undefined` 会变成空字符串。

### `bind:files` 的值只能是 `null`、`undefined` 或 `FileList`

`bind:files` 现在是双向绑定。因此，在设置值时，它必须是假值（`null` 或 `undefined`）或 `FileList` 类型。

### 绑定现在会响应表单重置

过去，绑定没有考虑表单的 `reset` 事件，因此值可能与 DOM 不同步。Svelte 5 通过在 document 上放置 `reset` 监听器并在必要时调用绑定修复了这一点。

### 不再导出 `walk`

`svelte/compiler` 为了方便曾经从 `estree-walker` 重新导出 `walk`。Svelte 5 不再如此，如需使用请直接从该包导入。

### `svelte:options` 内不允许有内容

在 Svelte 4 中，你可以在 `<svelte:options />` 标签内写内容。它会被忽略，但你可以写点东西进去。在 Svelte 5 中，该标签内的内容会导致编译错误。

### 声明式影子根中的 `<slot>` 元素会被保留

Svelte 4 会在所有位置把 `<slot />` 标签替换为它自己的插槽版本。Svelte 5 在 `<slot />` 是 `<template shadowrootmode="...">` 元素的子元素时会保留它们。

### `<svelte:element>` 的标签必须是表达式

在 Svelte 4 中，`<svelte:element this="div">` 是合法代码。这几乎没什么意义——你完全可以直接写 `<div>`。在极少数你_确实_因为某种原因需要使用字面量的情况下，可以这样写：

```svelte
<svelte:element this=+++{+++"div"+++}+++>
```

注意，Svelte 4 在判断可以应用哪些 `bind:` 指令时，会把 `<svelte:element this="input">`（例如）与 `<input>` 同等对待，而 Svelte 5 不会。

### `mount` 默认播放过渡

用于渲染组件树的 `mount` 函数默认播放过渡，除非 `intro` 选项设为 `false`。这与旧版类组件不同，后者手动实例化时默认不播放过渡。

### `<img src={...}>` 和 `{@html ...}` 的水合不匹配不会被修复

在 Svelte 4 中，如果 `src` 属性或 `{@html ...}` 标签的值在服务端与客户端之间不同（即水合不匹配），不匹配会被修复。这开销很大：设置 `src` 属性（即使结果相同）会导致图片和 iframe 重新加载，重新插入一大段 HTML 也很慢。

由于这类不匹配极其罕见，Svelte 5 假定值没有变化，但在开发模式下如果发现变化会发出警告。要强制更新，可以这样做：

```svelte
<script>
	let { markup, src } = $props();

	if (typeof window !== 'undefined') {
		// stash the values...
		const initial = { markup, src };

		// unset them...
		markup = src = undefined;

		$effect(() => {
			// ...and reset after we've mounted
			markup = initial.markup;
			src = initial.src;
		});
	}
</script>

{@html markup}
<img {src} />
```

### 水合的工作方式不同

Svelte 5 在服务端渲染时使用注释，以便在客户端进行更健壮、更高效的水合。因此，如果你打算对 HTML 输出进行水合，就不要移除其中的注释；如果你手工编写了要由 Svelte 组件水合的 HTML，就需要调整该 HTML，在正确位置加入这些注释。

### `onevent` 属性被委托

事件属性取代事件指令：不再写 `on:click={handler}`，而是写 `onclick={handler}`。为向后兼容，`on:event` 语法仍受支持，行为与 Svelte 4 相同。不过某些 `onevent` 属性会被委托，因此你需要注意不要手动阻止事件传播，否则它们可能永远无法到达根部的该类型事件监听器。

### `--style-props` 使用不同的元素

使用 CSS 自定义属性时，Svelte 5 会用额外的 `<svelte-css-wrapper>` 元素而不是 `<div>` 包裹组件。

<!-- TODO in final docs, add link to corresponding section for more details -->
## 核心要点总结

- 用 `$state`、`$derived`、`$effect`、`$props` 取代隐式响应性写法；旧语法仍可混用。
- 事件改用 `onclick` 等属性与回调属性，事件修饰符需用包装函数或 `event.preventDefault()`。
- 插槽由代码片段与 `children` 属性取代；迁移脚本可自动完成大部分改写。
- 组件不再是类，实例化改用 `mount`/`hydrate`，销毁用 `unmount`。
- 符文模式下状态被深度代理、绑定需 `$bindable()`，且 `accessors`/`immutable` 选项被忽略。
- 空白处理、HTML 结构、CSS 作用域与错误码命名均有变化，升级时需逐项核对。

---

# <a id="doc-07-misc-08-custom-renderers"></a> 自定义渲染器

默认情况下，Svelte 组件会渲染到 DOM。_自定义渲染器_让它们改为渲染到其他目标——例如 WebGL 场景、原生移动 UI、终端或 PDF 文档——同时你仍然可以编写普通的 Svelte 组件，照常使用状态、属性（props）、控制流以及所有你熟悉的能力。

渲染器是一个小对象，它告诉 Svelte 如何在目标环境中创建、排列和更新节点。其余工作都由 Svelte 负责。

该功能目前处于实验阶段，你必须在[配置](/docs/kit/configuration) Svelte 的地方（通常是 `svelte.config.js` 或 `vite.config.js`）添加 `experimental.customRenderer` 选项以显式启用：

```js
/// file: vite.config.js
import { defineConfig } from 'vite';
import { svelte } from '@sveltejs/vite-plugin-svelte';

export default defineConfig({
	plugins: [
		svelte({
			compilerOptions: {
				experimental: {
					+++customRenderer: true+++
				}
			}
		})
	]
});
```

在该实验性标记移除之前，API 可能发生变化。


## 选择渲染器

把选项设为 `true` 后，组件仍会渲染到 DOM，除非它们另有指定。组件通过 [`<svelte:options>`](svelte-options) 引用导出渲染器的模块，从而选择渲染器：

```svelte
<!--- file: Scene.svelte --->
<svelte:options customRenderer="three-renderer" />

<script>
	let { speed } = $props();
	let rotation = $state(0);
</script>

<mesh rotation={[0, rotation, 0]} onclick={() => (rotation += speed)}>
	<boxGeometry args={[1, 1, 1]} />
</mesh>
```

> [!NOTE] `three-renderer` 是一个虚构的包，在本页中作为示例贯穿始终。

自定义渲染器组件中的元素（这里是 `<mesh>` 和 `<boxGeometry>`）对 Svelte 没有特殊含义。Svelte 会把它们的名称和属性交给渲染器，由渲染器决定如何处理。

模块路径的解析方式与组件中的其他导入一样，因此它可以是包名、别名，或相对于组件的路径（`customRenderer="./renderer.js"`）。

### 设置默认渲染器

如果大多数组件都使用同一个渲染器，你可以传入模块路径而不是 `true`，把它设为默认渲染器：

```js
/// file: vite.config.js
import { defineConfig } from 'vite';
import { svelte } from '@sveltejs/vite-plugin-svelte';

export default defineConfig({
	plugins: [
		svelte({
			compilerOptions: {
				experimental: {
					+++customRenderer: 'three-renderer'+++
				}
			}
		})
	]
});
```

单个组件仍然可以选择不同的渲染器，或通过 `<svelte:options customRenderer={null} />` 完全不使用自定义渲染器。

每个组件都会导入默认渲染器模块，因此全局配置的路径不能是相对路径——它会相对于每个组件解析，而不是相对于配置文件。请使用包名、形如 `#lib/renderer.js` 的子路径导入，或绝对路径。

### 按文件选择渲染器

为了更精细的控制，可以传入一个函数。它接收每个组件的文件名，返回该组件使用的渲染器模块，或返回 `null` 表示使用 DOM：

```js
/// file: vite.config.js
import { defineConfig } from 'vite';
import { svelte } from '@sveltejs/vite-plugin-svelte';

export default defineConfig({
	plugins: [
		svelte({
			compilerOptions: {
				experimental: {
+++					customRenderer: ({ filename }) => {
						return filename.includes('/src/scene/') ? 'three-renderer' : null;
					}+++
				}
			}
		})
	]
});
```

由于该函数知道自己正在为哪个文件做选择，它也可以返回相对于该文件的路径。组件中的 `<svelte:options customRenderer={...}>` 优先于该函数。


<a id="Running-outside-the-browser"></a>
## 在浏览器之外运行

许多渲染器面向根本不是浏览器的环境，例如终端、PDF 生成器、原生运行时或测试运行器。在这些环境中，`svelte` 通常会解析到服务端实现，它把组件渲染成 HTML 字符串，而不是真正运行组件。

要在这些环境中使用自定义渲染器，请添加 `svelte-custom-renderer` [解析条件](https://nodejs.org/api/packages.html#conditional-exports)，使 `svelte` 解析到真正运行组件的实现。在 Node 中，用 `--conditions=svelte-custom-renderer` 运行代码。如果使用打包工具，请把 `svelte-custom-renderer` 加入其解析条件列表。如果缺少该条件，Svelte 会抛出错误并说明该怎么做。

和任何 Svelte 应用一样，组件仍然需要编译——例如用 Vite 和 `vite-plugin-svelte` 打包它们。

例如，下面是一个在终端中运行的时钟：

```svelte
<!--- file: Clock.svelte --->
<svelte:options customRenderer="terminal-renderer" />

<script>
	let time = $state(new Date());

	$effect(() => {
		const interval = setInterval(() => (time = new Date()), 1000);
		return () => clearInterval(interval);
	});
</script>

<box border="round" padding={1}>
	<text bold>The time is {time.toLocaleTimeString()}</text>
</box>
```

要启动它，请把渲染器以及由该渲染器创建的目标一起传给 [`mount`](svelte#mount)：

```js
/// file: main.js
// @filename: ambient.d.ts
declare module 'terminal-renderer' {
	interface TerminalRendererFragment {}
	interface TerminalRendererElement {}
	interface TerminalRendererText {}
	interface TerminalRendererComment {}

	type TerminalNodes = {
		fragment: TerminalRendererFragment;
		element: TerminalRendererElement;
		text: TerminalRendererText;
		comment: TerminalRendererComment;
	}

	const renderer: import('svelte/renderer').Renderer<TerminalNodes>;
	export default renderer;

	export function draw(fragment: TerminalRendererFragment): void;
}
// @filename: index.js
// ---cut---
import { mount } from 'svelte';
import renderer, { draw } from 'terminal-renderer';
import Clock from './Clock.svelte';

const screen = renderer.createFragment();

mount(Clock, {
	target: screen,
	renderer
});

// draw `screen` to the terminal, and again whenever it changes
draw(screen);
```

> [!NOTE] 和 `three-renderer` 一样，`terminal-renderer` 也是虚构的。真正的终端渲染器会在 Svelte 每次改动时调用 `insert`、`setText` 等方法来重绘屏幕。

每秒钟，副作用都会更新 `time`，Svelte 通过渲染器更新文本节点，渲染器随即重绘屏幕。PDF 渲染器的工作方式类似，只不过不是持续绘制，而是在 `mount` 返回后把渲染内容转换成 PDF。

`props`、组件导出和 [`unmount`](svelte#unmount) 的工作方式与在 DOM 中一致。


## 在浏览器中使用

在浏览器中，只要渲染器支持在 DOM 内部使用，你就可以像使用其他组件一样，在普通 Svelte 应用里使用自定义渲染器组件。大多数面向浏览器的渲染器都支持这一点，但请查阅渲染器文档，并参见[混合渲染器](#Mixing-renderers)了解其工作原理：

```svelte
<!--- file: App.svelte --->
<script>
	import Scene from './Scene.svelte';
</script>

<h1>My scene</h1>

<canvas width="800" height="600">
	<Scene speed={0.1} />
</canvas>
```

你也可以通过把渲染器以及由该渲染器创建的目标一起传给 [`mount`](svelte#mount)，用自定义渲染器渲染整个应用，就像上文的[终端示例](#Running-outside-the-browser)那样：

```js
/// file: main.js
// @filename: ambient.d.ts
declare module 'three-renderer' {
	interface ThreeRendererFragment {}
	interface ThreeRendererElement {}
	interface ThreeRendererText {}
	interface ThreeRendererComment {}

	type ThreeNodes = {
		fragment: ThreeRendererFragment;
		element: ThreeRendererElement;
		text: ThreeRendererText;
		comment: ThreeRendererComment;
	}

	const renderer: import('svelte/renderer').Renderer<ThreeNodes>;
	export default renderer;

	export function draw(fragment: ThreeRendererFragment): void;
}
// @filename: index.js
// ---cut---
import { mount } from 'svelte';
import renderer from 'three-renderer';
import Scene from './Scene.svelte';

const root = renderer.createFragment();

mount(Scene, {
	target: root,
	renderer,
	props: { speed: 0.1 }
});

// `root` now contains the scene's nodes
```


## 支持的能力

自定义渲染器组件支持 Svelte 的大部分能力，包括符文、属性（props）、[代码片段](snippet)、组件、[上下文](context)、[`{#if}`](if)、[`{#each}`](each)、[`{#key}`](key) 和 [`{#await}`](await) 块、[`<svelte:boundary>`](svelte-boundary)、[`<svelte:element>`](svelte-element)、[附件](@attach)、[`await` 表达式](await-expressions)、组件上的 `bind:` 以及元素上的 `bind:this`（它提供渲染器的元素节点）。

属性（包括 `class`、`style`、`class:` 和 `style:`）会作为属性传给渲染器（参见[编写渲染器](#Writing-a-renderer)）。像 `onclick` 这样的事件属性会传给渲染器的 `addEventListener`。

有些特性只对 DOM 有意义，在自定义渲染器组件中会导致编译错误：

- 元素上的 `bind:`，但 `bind:this` 除外
- [过渡](transition)（`transition:`、`in:` 和 `out:`）以及[动画](animate)（`animate:`）
- 旧版 [`on:`](legacy-on) 指令
- [`{@html ...}`](@html)
- [`<svelte:head>`](svelte-head)、[`<svelte:window>`](svelte-window)、[`<svelte:document>`](svelte-document) 和 [`<svelte:body>`](svelte-body)
- `<svelte:options css="injected" />`

### 样式

Svelte 仍会对自定义渲染器组件的 `<style>` 进行作用域处理，给适用元素添加类似 `svelte-xyz123` 的类，但不会把样式注入页面——渲染器能否利用 CSS 取决于渲染器自身。

如果在编译器选项中设置了 `css: 'injected'`（某些配置在开发模式下会这样做），自定义渲染器组件会忽略它。在自定义渲染器组件中设置 `<svelte:options css="injected" />` 会报错。

### 服务端渲染

自定义渲染器组件在服务端渲染期间不会输出任何内容。如果自定义渲染器在浏览器中使用，组件会在页面加载后于浏览器中创建。组件周围的 DOM 照常进行服务端渲染和水合。


<a id="Writing-a-renderer"></a>
## 编写渲染器

渲染器模块的默认导出是由 `svelte/renderer` 中的 `createRenderer` 创建的对象。下面是一个渲染到普通 JavaScript 对象的完整渲染器，它是动手实验的好起点。真正的渲染器会调用它面向的平台——例如创建原生视图、场景对象等。

```js
// @noErrors
/// file: renderer.js
import { createRenderer } from 'svelte/renderer';

export default createRenderer({
	createFragment() {
		return { type: 'fragment', children: [], parent: null };
	},
	createElement(name) {
		return {
			type: 'element',
			name,
			attributes: {},
			listeners: {},
			children: [],
			parent: null
		};
	},
	createText(data) {
		return { type: 'text', data, parent: null };
	},
	createComment(data) {
		return { type: 'comment', data, parent: null };
	},

	getNodeType(node) {
		return node.type;
	},
	getText(node) {
		return node.data;
	},
	setText(node, text) {
		node.data = text;
	},

	getAttribute(element, name) {
		return element.attributes[name] ?? null;
	},
	setAttribute(element, name, value) {
		element.attributes[name] = value;
	},
	removeAttribute(element, name) {
		delete element.attributes[name];
	},
	hasAttribute(element, name) {
		return name in element.attributes;
	},

	getFirstChild(node) {
		return node.children[0] ?? null;
	},
	getLastChild(node) {
		return node.children.at(-1) ?? null;
	},
	getNextSibling(node) {
		const siblings = node.parent?.children ?? [];
		return siblings[siblings.indexOf(node) + 1] ?? null;
	},
	getParent(node) {
		return node.parent;
	},

	insert(parent, node, anchor) {
		// inserting a fragment inserts its children, and leaves it empty
		const nodes = node.type === 'fragment' ? node.children.splice(0) : [node];

		// if necessary, remove the child from its existing parent
		for (const child of nodes) this.remove(child);

		const index = anchor ? parent.children.indexOf(anchor) : parent.children.length;
		parent.children.splice(index, 0, ...nodes);

		for (const child of nodes) child.parent = parent;
	},
	remove(node) {
		if (node.parent) {
			node.parent.children.splice(node.parent.children.indexOf(node), 1);
			node.parent = null;
		}
	},

	addEventListener(element, type, handler) {
		(element.listeners[type] ??= new Set()).add(handler);
	},
	removeEventListener(element, type, handler) {
		element.listeners[type]?.delete(handler);
	}
});
```

> [!NOTE] `createRenderer` 会原样返回其参数——它的作用只是提供类型安全。

以下各节描述 Svelte 对每种方法的期望。

### 节点

Svelte 使用四类节点：片段、元素、文本节点和注释。它们可以是任何对你的渲染器有意义的对象。

- `createFragment()` 创建片段，它是若干节点的临时容器。当片段被插入某处时，其子节点会被移动到那里，片段本身被清空。片段也用作挂载目标
- `createElement(name)` 创建具有给定名称的元素，例如 `'mesh'`（哪些元素可用由你为渲染目标决定）
- `createText(data)` 创建文本节点
- `createComment(data)` 创建注释。Svelte 用注释作为不可见的标记，例如记住 `{#if}` 块的内容应放在哪里，因此它们不需要被显示
- `getNodeType(node)` 返回 `'fragment'`、`'element'`、`'text'` 或 `'comment'`
- `getText(node)` 返回文本节点的文本，或注释的数据
- `setText(node, text)` 修改文本节点的文本

### 树

- `insert(parent, node, anchor)` 把 `node` 插入到 `parent` 中 `anchor` 之前；如果 `anchor` 为 `null`，则插到末尾。该节点可能已经在树中，此时应移动它
- `remove(node)` 从父节点中移除节点
- `getParent(node)`、`getFirstChild(node)`、`getLastChild(node)` 和 `getNextSibling(node)` 返回对应的节点，或 `null`

### 属性

- `setAttribute(element, name, value)` 会对每个属性调用，传入的值保持组件中的原样——数字、数组、对象、函数等——而不是转换为字符串。这也包括在 DOM 中属于 property 而非 attribute 的项，如 `value` 和 `checked`。你的渲染器把它们当作属性、特性还是其他东西，完全由你决定
- 当值为 `null` 或 `undefined` 时，会调用 `removeAttribute(element, name)` 而不是 `setAttribute`
- `getAttribute(element, name)` 返回当前值；如果属性未设置，则返回 `null`
- `hasAttribute(element, name)` 返回属性是否已设置。Svelte 用它而不是检查 `getAttribute` 是否返回 `null`，因此在你的渲染器中，属性可以已设置但值仍为 `null`

`class` 和 `style` 始终以字符串形式传入。Svelte 会把 `class` 属性与所有 `class:` 指令和作用域类合并，把 `style` 属性与所有 `style:` 指令合并，然后一次性设置结果。

### 事件

- `addEventListener(element, type, handler, options)` 会针对 `onclick` 等事件属性调用，`options` 描述监听器是捕获型（`onclickcapture`）还是被动型。事件发生时请调用 `handler`——你可以传入任何对渲染器有意义的参数，它们会被转发给组件中的事件处理器
- `removeEventListener(element, type, handler, options)` 移除监听器。和 DOM 一样，元素被移除时 Svelte 不会调用它：元素及其监听器应一起被丢弃

### 跨越

`embed` 和 `host` 是可选的，只有当你的渲染器需要与 DOM 或其他渲染器组合时才需要。它们将在[下文](#Mixing-renderers)介绍。

## TypeScript

如果你用 TypeScript 编写渲染器，请把节点类型传给 `createRenderer`，这样每个方法的参数都会带有类型：

```ts
// @noErrors
import { createRenderer } from 'svelte/renderer';

export default createRenderer<{
	fragment: SceneFragment;
	element: SceneObject;
	text: SceneText;
	comment: SceneMarker;
}>({
	// ...
});
```

如果不传，节点类型会从 `createFragment`、`createElement`、`createText` 和 `createComment` 的返回类型推断出来，前提是这些方法在对象中排在前面。显式传入这些类型能得到更清晰的错误信息，而且不受顺序限制。

`Renderer` 类型也从 `svelte/renderer` 导出，供处理渲染器的代码使用，例如包装渲染器的函数。它接收同样的节点类型记录：`Renderer<{ fragment: ...; element: ...; text: ...; comment: ... }>`。


<a id="Mixing-renderers"></a>
## 混合渲染器

只要涉及的渲染器有所准备，使用不同渲染器的组件就可以相互嵌套。一个页面可以包含 3D 场景，场景内又可以包含 DOM 内容，例如浮在 3D 对象上的 HTML 标签。上下文、属性（props）、代码片段、[错误边界](svelte-boundary)和响应性都能跨越边界工作。

如果你使用某个渲染器库，其文档应说明它的组件可以在哪里使用。本节其余内容面向渲染器作者。

一个渲染器的内容出现在另一个渲染器内容中的地方称为_跨越点_。外层渲染器是_宿主_，内层是_访客_。在每个跨越点，Svelte 需要两样东西：

- 一个由访客拥有的 `container`，访客的内容会渲染到其中
- 可选地，一个由宿主拥有的 `node`，用于在宿主的树中表示访客的内容。如果没有它，Svelte 会插入一个空文本节点

渲染器通过两个可选方法 `embed` 和 `host` 提供这些内容：

- `embed` 在访客上调用，含义是“我知道如何把我的内容放进另一个渲染器的树中”
- `host` 在宿主上调用，含义是“我知道如何在我的树中为另一个渲染器的内容腾出位置”

Svelte 会先尝试访客的 `embed`，再尝试宿主的 `host`。如果两者都不存在，就会抛出错误。DOM 没有这两个方法，因此在混合应用中总是由自定义渲染器提供它们：

| 场景                              | 被调用的方法                          | 示例                                  |
| -------------------------------------- | --------------------------------------- | ---------------------------------------- |
| DOM 内的自定义渲染器内容         | 自定义渲染器的 `embed`           | 普通页面中的 WebGL 场景          |
| 自定义渲染器内的 DOM 内容       | 自定义渲染器的 `host`            | 浮在 3D 场景上的 HTML 标签     |
| 渲染器 B 内的渲染器 A 内容      | A 的 `embed`，若 A 没有则用 B 的 `host` | 原生应用中的图表渲染器     |

换句话说：如果你的渲染器会用在 DOM 应用中（大多数渲染器都是如此），就实现 `embed`。如果希望 DOM 内容（或其他渲染器的内容）能出现在你的渲染器树中，就实现 `host`。


### `embed`

`embed` 接收宿主渲染器（对 DOM 为 `null`），以及内容渲染位置的 `parent` 和 `anchor`。下面是一个 canvas 渲染器如何利用它渲染到用户编写的 `<canvas>` 元素中，或在没有该元素时自行创建 canvas：

```js
// @noErrors
export default createRenderer({
	// ...

	embed({ host, parent }) {
		if (host !== null) {
			throw new Error('The canvas renderer can only be used inside the DOM');
		}

		const canvas = parent instanceof HTMLCanvasElement ? parent : document.createElement('canvas');
		const scene = create_scene(canvas);

		return {
			// only insert a canvas if we created one
			node: canvas === parent ? undefined : canvas,
			// the scene's root node, which the content is rendered into
			container: scene.root,
			// called once the content has been removed
			destroy: () => scene.dispose()
		};
	}
});
```

和这个例子一样，抛出错误是拒绝某个你的渲染器不支持的位置的最佳方式。它也能用来表达“只能在 `<canvas>` 内”这样的要求。

### `host`

`host` 正好相反。它接收访客渲染器（对 DOM 为 `null`），返回你的渲染器中的一个 `node` 以放进你的树，以及一个由访客拥有的 `container`：

```js
// @noErrors
export default createRenderer({
	// ...

	host({ guest }) {
		if (guest !== null) {
			throw new Error('Only DOM content can be rendered inside a scene');
		}

		// a scene object that displays a DOM element as an overlay
		const overlay = create_overlay();

		return {
			node: overlay,
			container: overlay.element,
			destroy: () => overlay.dispose()
		};
	}
});
```

### 跨越规则

- `embed` 和 `host` 在创建组件（或代码片段）时同步调用，每个跨越点调用一次。组件的每个实例都有自己独立的调用。
- `parent` 可能尚未附加到任何地方。如果组件位于其父级标记的最外层，`parent` 是一个尚未插入的片段，因此不要在这些方法中测量布局或假定页面已连接。如果组件直接位于某个元素内（如上面的 `<canvas>`），`parent` 就是该元素。
- Svelte 负责在宿主树中插入和移除 `node`，并在 `container` 中插入和移除内容。`destroy` 在这些操作全部之后调用，因此只应用它释放你自己的资源——不要自行移除 `node` 或内容。
- 多个跨越点可以共享一个容器，例如多个场景绘制到同一个 canvas 上。Svelte 会让它们的内容与宿主树中节点的顺序保持一致，包括通过带键 `{#each}` 块重排时的情况。
- DOM 事件处理器（如 `onclick`）在 DOM 容器内可以正常工作，即使该容器并不属于页面。事件不会在不同渲染器之间传播。
- 代码片段可以在渲染器之间传递，前提是它们由启用了 `experimental.customRenderer` 编译的组件创建。通过 [`createRawSnippet`](svelte#createRawSnippet) 创建的代码片段无法由自定义渲染器渲染。

## 核心要点总结

- 自定义渲染器通过 `experimental.customRenderer` 启用，组件用 `<svelte:options>` 选择渲染器。
- 可在非浏览器环境运行，需添加 `svelte-custom-renderer` 解析条件。
- 渲染器实现节点创建、树操作、属性与事件等接口；`embed`/`host` 用于与其他渲染器混合。
- 过渡、动画、`{@html ...}` 及多数特殊元素在自定义渲染器中不受支持。
- 自定义渲染器组件在服务端渲染时不产生输出，样式不会注入页面。

---

# <a id="doc-07-misc-99-faq"></a> 常见问题

## 我刚接触 Svelte，应该从哪里开始？

我们认为最好的入门方式是完整体验交互式[教程](/tutorial)。其中的每一步都聚焦于一个具体方面，容易上手。你可以直接在浏览器中编辑并运行真正的 Svelte 组件。

大约五到十分钟就足以让你上手；一个半小时左右可以完成整个教程。

## 可以在哪里获得支持？

如果你的问题与某种语法有关，可以从[参考文档](/docs/svelte)开始查起。

Stack Overflow 是提问代码级问题或排查具体错误的热门论坛。可以浏览带有 [Svelte](https://stackoverflow.com/questions/tagged/svelte+or+svelte-3) 标签的既有问题，也可以[提出自己的问题](https://stackoverflow.com/questions/ask?tags=svelte)！

还有一些在线论坛和聊天室，非常适合讨论最佳实践、应用架构，或者只是结识其他 Svelte 用户。例如[我们的 Discord](/chat) 和 [Reddit 频道](https://www.reddit.com/r/sveltejs/)。如果你有可以明确回答的代码级问题，Stack Overflow 通常更合适。

## 有第三方资源吗？

Svelte Society 维护了一份[书籍与视频列表](https://sveltesociety.dev/collection/a-list-of-books-and-courses-ac01dd10363184fa)。

## 如何让 VS Code 为 .svelte 文件提供语法高亮？

可以使用[Svelte 官方 VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode)。

## 有没有工具可以自动格式化 .svelte 文件？

可以使用 prettier，并搭配 [prettier-plugin-svelte](https://www.npmjs.com/package/prettier-plugin-svelte) 插件。

## 如何为组件编写文档？

在使用 Svelte 语言服务的编辑器中，可以用特定格式的注释为组件、函数和导出内容编写文档。

````svelte
<script>
	/** What should we call the user? */
	export let name = 'world';
</script>

<!--
@component
Here's some documentation for this component.
It will show up on hover.

- You can use markdown here.
- You can also use code blocks here.
- Usage:
  ```svelte
  <main name="Arethra">
  ```
-->
<main>
	<h1>
		Hello, {name}
	</h1>
</main>
````

注意：在描述组件的 HTML 注释中，`@component` 是必需的。

## Svelte 能支撑大型项目吗？

可以。Svelte 把每个组件编译为 JavaScript，这些代码使用所有组件共享的运行时，因此应用中的 JavaScript 就是这个运行时加上各个组件编译后的代码。Svelte 5 的运行时比 Svelte 4 更大，但它把组件编译成更少的代码，因此增加组件带来的成本比过去更低。

[SvelteKit](/docs/kit)[只加载当前页面所需的代码](/docs/kit/performance)，因此访客下载的内容取决于他们访问的页面，而非整个应用的大小。要查看最终打包了哪些内容，可以使用 [rollup-plugin-visualizer](https://www.npmjs.com/package/rollup-plugin-visualizer) 等打包可视化工具。

## 有 UI 组件库吗？

[包列表页面](/packages)列出了多个[UI 组件库](/packages#component-libraries)以及一些独立组件。


## 如何测试 Svelte 应用？

应用的结构以及逻辑的定义位置，决定了确保它得到充分测试的最佳方式。需要注意，并非所有逻辑都应放在组件内部——数据转换、跨组件状态管理和日志记录等都属于这类逻辑。请记住，Svelte 库本身有自己的测试套件，因此你无须为验证 Svelte 提供的实现细节而编写测试。

Svelte 应用通常包含三种不同类型的测试：单元测试、组件测试和端到端（E2E）测试。

_单元测试_：专注于独立测试业务逻辑，通常是验证单个函数和边界情况。通过缩小测试覆盖的表面积，可以让测试保持精简和快速；从 Svelte 组件中尽可能多地抽取逻辑，就能用单元测试覆盖应用的更多部分。创建新的 SvelteKit 项目时，系统会询问是否要设置 [Vitest](https://vitest.dev/) 用于单元测试。也可以使用其他多种测试运行器。

_组件测试_：要验证 Svelte 组件在整个生命周期中按预期挂载和交互，需要使用提供文档对象模型（DOM）的工具。组件可以被编译（因为 Svelte 是编译器而非普通库）并挂载，以便对元素结构、监听器、状态以及 Svelte 组件提供的其他能力进行断言。组件测试工具的范围很广：从 jsdom 这类内存实现搭配 [Vitest](https://vitest.dev/) 等测试运行器，到利用真实浏览器提供可视化测试能力的方案，如 [Playwright](https://playwright.dev/docs/test-components) 或 [Cypress](https://www.cypress.io/)。

_端到端测试_：要确保用户能够与你的应用交互，就需要以尽可能接近生产环境的方式对应用整体进行测试。这需要通过编写端到端（E2E）测试来加载已部署版本的应用并与之交互，从而模拟用户的实际操作。创建新的 SvelteKit 项目时，系统会询问是否要设置 [Playwright](https://playwright.dev/) 用于端到端测试。也可以使用许多其他端到端测试库。

以下是开始测试时可以参考的一些资源：

- [Svelte 测试文档](/docs/svelte/testing)
- [使用 Svelte CLI 设置 Vitest](/docs/cli/vitest)
- [Svelte Testing Library](https://testing-library.com/docs/svelte-testing-library/example/)
- [在 Cypress 中进行 Svelte 组件测试](https://docs.cypress.io/guides/component-testing/svelte/overview)
- [使用 uvu 测试运行器与 JSDOM 的示例](https://github.com/lukeed/uvu/tree/master/examples/svelte)
- [使用 Vitest 与 Playwright 测试 Svelte 组件](https://davipon.hashnode.dev/test-svelte-component-using-vitest-playwright)
- [使用 WebdriverIO 进行组件测试](https://webdriver.io/docs/component-testing/svelte)

## 有路由库吗？

官方路由库是 [SvelteKit](/docs/kit)。它在一个易用的包中提供了基于文件系统的路由、服务端渲染（SSR）和热模块替换（HMR）。它与 React 的 Next.js、Vue 的 Nuxt.js 有相似之处。SvelteKit 还支持客户端应用的哈希路由。

当然，你也可以使用任何路由库。[包列表页面](/packages#routing)列出了一些可用的路由方案。

## 如何用 Svelte 编写移动应用？

尽管大多数移动应用并非用 JavaScript 编写，但如果你希望在构建移动应用时复用已有的 Svelte 组件和知识，可以用 [Tauri](https://v2.tauri.app/start/frontend/sveltekit/) 或 [Capacitor](https://capacitorjs.com/solution/svelte) 把 [SvelteKit 单页应用](https://kit.svelte.dev/docs/single-page-apps)改造为移动应用。两个平台都提供插件，支持相机、地理定位和推送通知等移动特性。

也可以使用 [Symbiote Native](https://docs.symbiote-native.dev/) 编写能编译为原生组件的 Svelte 应用，它基于 React Native 提供的基础设施。

Svelte 5 还实验性支持[自定义渲染器](custom-renderers)，让 Svelte 组件可以渲染到 DOM 之外的目标上。这将支持 Lynx JS、Svelte Native 等更多移动框架，Symbiote Native 也会采用这套 API。Svelte 4 曾支持 Svelte Native，但 Svelte 5 目前尚不支持。Svelte Native 允许你用包含[NativeScript UI 组件](https://docs.nativescript.org/ui/)而非 DOM 元素的 Svelte 组件编写 NativeScript 应用。

## 能否让 Svelte 不要移除未使用的样式？

不能。Svelte 会移除这些样式并发出警告，以防出现原本会发生的问题。

Svelte 的作用域样式机制会为给定组件生成一个唯一的类，把它加到组件中受 Svelte 控制的相关元素上，然后再把它加到该组件样式中的每个选择器上。当编译器无法看出某个样式选择器作用于哪些元素时，保留它会有两种糟糕的选择：

- 如果保留选择器并加上作用域类，它很可能无法匹配组件中预期的元素；如果元素来自子组件或 `{@html ...}`，则一定无法匹配。
- 如果保留选择器但不加作用域类，该样式就会变成全局样式，影响整个页面。

如果你需要为 Svelte 在编译时无法识别的内容设置样式，就必须通过使用 `:global(...)` 显式选择全局样式。同时请记住，`:global(...)` 也可以只包裹选择器的一部分。`.foo :global(.bar) { ... }` 会为组件的 `.foo` 元素内出现的所有 `.bar` 元素设置样式。只要当前组件中有某个父元素可以作为起点，这类部分全局的选择器几乎总能满足你的需求。

## Svelte v2 还能使用吗？

它不会再添加新功能，而且很可能只有在缺陷极其严重或涉及安全漏洞时才会得到修复。

文档仍然可以在[这里](https://github.com/sveltejs/v2.svelte.dev/tree/master/content)找到。

## 如何实现热模块替换？

建议使用 [SvelteKit](/docs/kit)，它开箱即用地支持热模块替换（HMR），并构建在 [Vite](https://vitejs.dev/) 和 [svelte-hmr](https://github.com/sveltejs/svelte-hmr) 之上。此外还有面向 [rollup](https://github.com/rixo/rollup-plugin-svelte-hot) 和 [webpack](https://github.com/sveltejs/svelte-loader) 的社区插件。

## 核心要点总结

- 入门首选交互式教程，代码级问题可到 Stack Overflow 提问。
- 测试分为单元测试、组件测试和端到端测试，逻辑应尽量从组件中抽离。
- 官方路由方案是 SvelteKit；移动应用可借助 Tauri、Capacitor 或自定义渲染器。
- 未使用样式会被移除；需要保留时应使用 `:global(...)` 显式声明。

---

# <a id="doc-07-misc-index"></a> 其他（Misc）

本部分包含最佳实践、测试、TypeScript、自定义元素、浏览器支持、迁移指南、自定义渲染器和常见问题等补充主题。

## 核心要点总结

- 最佳实践：编写高性能、健壮的现代 Svelte 代码的建议。
- 测试：组件与单元测试方法。
- TypeScript：类型标注与配置。
- 自定义元素与自定义渲染器：高级集成能力。
- 迁移指南：从 Svelte 4 迁移到 5，以及旧版迁移说明。
- 常见问题与浏览器支持信息。

---

# <a id="doc-98-reference-generated-client-errors"></a> 客户端错误

<!-- 本文件由 scripts/process-messages/index.js 自动生成，请勿直接编辑；此处为对应中文译文。 -->

<!-- This file is generated by scripts/process-messages/index.js. Do not edit! -->

### async_derived_orphan

```
Can only create a `$derived(...)` with an `await` expression during component initialization or in a declaration tag
```

Svelte 中有两类响应式计算——[`$derived`](/docs/svelte/$derived)和[`$effect`](/docs/svelte/$effect)。派生值通常可以在任意位置创建，因为它们是_惰性_运行的，且在无人引用时可以被[垃圾回收](https://developer.mozilla.org/en-US/docs/Glossary/Garbage_collection)。相比之下，副作用会在依赖变化时立即重新运行，直到被销毁为止。

因此，副作用只能在其他副作用内部（或[副作用根](/docs/svelte/$effect#$effect.root)内部，例如首次挂载组件时创建的那个）创建，这样 Svelte 才知道何时销毁它们。

当派生值中包含 `await` 表达式时，会用到一点小技巧：如果等到读取 `$derived(await getPromise())` 时才调用 `getPromise`，那就太迟了，因此改由一个副作用提前调用它，并在值可用时通知 Svelte。但由于这里使用了副作用，这种写法只能出现在组件初始化期间或[声明标签](/docs/svelte/declaration-tags)中。

### bind_invalid_checkbox_value

```
Using `bind:value` together with a checkbox input is not allowed. Use `bind:checked` instead
```

### bind_invalid_export

```
Component %component% has an export named `%key%` that a consumer component is trying to access using `bind:%key%`, which is disallowed. Instead, use `bind:this` (e.g. `<%name% bind:this={component} />`) and then access the property on the bound component instance (e.g. `component.%key%`)
```

### bind_not_bindable

```
A component is attempting to bind to a non-bindable property `%key%` belonging to %component% (i.e. `<%name% bind:%key%={...}>`). To mark a property as bindable: `let { %key% = $bindable() } = $props()`
```

### component_api_changed

```
Calling `%method%` on a component instance (of %component%) is no longer valid in Svelte 5
```

更多信息请参阅[迁移指南](/docs/svelte/v5-migration-guide#Components-are-no-longer-classes)。

### component_api_invalid_new

```
Attempted to instantiate %component% with `new %name%`, which is no longer valid in Svelte 5. If this component is not under your control, set the `compatibility.componentApi` compiler option to `4` to keep it working.
```

更多信息请参阅[迁移指南](/docs/svelte/v5-migration-guide#Components-are-no-longer-classes)。

### custom_renderer_unsupported_operation

```
`%operation%` is not supported when rendering with a custom renderer
```

Svelte 的部分内部机制只适用于 DOM，在自定义渲染器启用时绝不应运行——例如 `{@html ...}` 和水合在自定义渲染器中不可用。如果执行到了这些代码路径，说明问题出在 Svelte 本身，而不是你的应用或渲染器，请[提交 issue](https://github.com/sveltejs/svelte/issues) 并附上可复现示例。

### derived_references_self

```
A derived value cannot reference itself recursively
```

### each_key_duplicate

```
Keyed each block has duplicate key at indexes %a% and %b%
```

```
Keyed each block has duplicate key `%value%` at indexes %a% and %b%
```

### each_key_volatile

```
Keyed each block has key that is not idempotent — the key for item at index %index% was `%a%` but is now `%b%`. Keys must be the same each time for a given item
```

带键 `each` 块中的键表达式，对同一项多次调用时必须返回相同的值。使用 `[item.a, item.b]` 这样的表达式每次都会创建新数组，它永远不会与自身相等。请改用原始值，或构造稳定的键，例如 `item.a + '-' + item.b`。

### effect_in_teardown

```
`%rune%` cannot be used inside an effect cleanup function
```

### effect_in_unowned_derived

```
Effect cannot be created inside a `$derived` value that was not itself created inside an effect
```

### effect_orphan

```
`%rune%` can only be used inside an effect (e.g. during component initialisation)
```

副作用只能在父级副作用运行期间创建。这意味着，例如，不能在事件处理函数中创建副作用，也不能在 `await` 表达式之后创建（除非该 `await` 直接位于组件的 `<script>` 标签内，而非异步函数内部）。

.svelte.js` 模块或 `<script module>` 块顶层的代码只在模块首次导入时运行一次，而不是在组件初始化期间运行，因此 `$effect`、`$effect.pre` 和 `$inspect` 也不能在那里使用。请把代码移入函数，再从组件 `<script>` 的顶层调用该函数。

在极少数情况下，可以使用 [`$effect.root`]($effect#$effect.root)，以便在正常的组件生命周期之外创建副作用。

### effect_pending_outside_reaction

```
`$effect.pending()` can only be called inside an effect or derived
```


### effect_update_depth_exceeded

```
Maximum update depth exceeded. This typically indicates that an effect reads and writes the same piece of state
```

如果副作用更新了自身所依赖的状态，它就会重新运行，并可能形成循环：

```js
let count = $state(0);

$effect(() => {
	// this both reads and writes `count`,
	// so will run in an infinite loop
	count += 1;
});
```

（在这种情况导致浏览器标签页崩溃之前，Svelte 会进行干预。）

数组变更操作也是如此，因为它们既读取又写入数组：

```js
let array = $state(['hello']);

$effect(() => {
	array.push('goodbye');
});
```

请注意，只要副作用最终能“稳定下来”，重新运行自身是没有问题的：

```js
let array = ['a', 'b', 'c'];
// ---cut---
$effect(() => {
	// this is okay, because sorting an already-sorted array
	// won't result in a mutation
	array.sort();
});
```

遇到此问题时，相关的值通常本就不应该是状态（例如，如果你在副作用中向 `logs` 数组追加内容，就把 `logs` 定义为普通数组，而不是 `$state([])`）。在极少数确实需要在副作用中写入状态的情况下——[这是应当避免的做法]($effect#When-not-to-use-$effect)——可以用 [untrack](svelte#untrack) 读取该状态，避免将其登记为依赖。

### flush_sync_in_effect

```
Cannot use `flushSync` inside an effect
```

`flushSync()` 函数可用于同步刷新所有待执行的副作用。当副作用正在刷新时不能调用它——换句话说，你可以在状态变更之后调用，但_不能_在副作用内部调用。

此限制仅在使用 `experimental.async` 选项时生效，该选项在 Svelte 6 中将默认启用。

### fork_discarded

```
Cannot commit a fork that was already discarded
```

### fork_timing

```
Cannot create a fork inside an effect or when state changes are pending
```

### get_abort_signal_after_await

```
`getAbortSignal()` cannot be called after an `await`
```

中止信号必须在派生值/副作用开始运行时就与之关联——如果等到 `await` 之后才关联，就太晚了。请先创建中止信号，再进行任何等待操作。

### get_abort_signal_outside_reaction

```
`getAbortSignal()` can only be called inside an effect or derived
```

### hydratable_missing_but_required

```
Expected to find a hydratable with key `%key%` during hydration, but did not.
```

当你在客户端渲染了一个服务端并未渲染的 `hydratable` 时，就会出现这种情况；这意味着它被迫退回到在水合期间以阻塞方式运行其函数。这会影响性能，因为它会阻塞水合，直到异步工作完成。

```svelte
<script>
  import { hydratable } from 'svelte';

	if (BROWSER) {
		// bad! nothing can become interactive until this asynchronous work is done
		await hydratable('foo', get_slow_random_number);
	}
</script>
```

### hydration_failed

```
Failed to hydrate the application
```

### invalid_bundler_config

```
Svelte's DOM operations have not been initialized. This can happen if a bundler incorrectly removes side-effect-only imports. Check the `sideEffects` setting in your package.json
```

Svelte 依赖仅产生副作用的导入语句来初始化 DOM 操作并启用运行时特性。如果某个库将 Svelte 打包进其发行产物，并将这些文件标记为无副作用（例如使用 `"sideEffects": false` 或 `"sideEffects": ["**/*.css"]`），那么使用该库的应用的打包器可能会移除这些导入。

如果你维护这个库，最好将 `svelte` 保持为外部依赖，而不是将其打包进去。如果你使用的库打包了 Svelte，请请其维护者修正打包配置。

### invalid_snippet_in_custom_renderer

```
`createRawSnippet` cannot be used with a custom renderer
```

### lifecycle_legacy_only

```
`%name%(...)` cannot be used in runes mode
```

### props_invalid_value

```
Cannot do `bind:%key%={undefined}` when `%key%` has a fallback value
```

### props_rest_readonly

```
Rest element properties of `$props()` such as `%property%` are readonly
```

### renderer_cannot_cross

```
Cannot render content belonging to %guest% inside %host%. A custom renderer must define `embed` or `host` to be combined with another renderer
```

### rune_outside_svelte

```
The `%rune%` rune is only available inside `.svelte` and `.svelte.js/ts` files
```

### snippet_renderer_mismatch

```
A snippet created in a component that was compiled without `experimental.customRenderer` cannot be rendered by a custom renderer
```

### state_descriptors_fixed

```
Property descriptors defined on `$state` objects must contain `value` and always be `enumerable`, `configurable` and `writable`.
```

### state_prototype_fixed

```
Cannot set prototype of `$state` object
```

### state_unsafe_mutation

```
Updating state inside `$derived(...)`, `$inspect(...)` or a template expression is forbidden. If the value should not be reactive, declare it without `$state`
```

当在计算 `$derived` 的过程中更新状态时，就会出现此错误。你可能是在试图一次性“派生”两个状态值时遇到它：

```svelte
<script>
	let count = $state(0);

	let even = $state(true);

	let odd = $derived.by(() => {
		even = count % 2 === 0;
		return !even;
	});
</script>

<button onclick={() => count++}>{count}</button>

<p>{count} is even: {even}</p>
<p>{count} is odd: {odd}</p>
```

这是被禁止的，因为它会引入不稳定性：如果 `<p>{count} is even: {even}</p>` 在 `odd` 重新计算之前被更新，那么 `even` 就是过期值。大多数情况下的解决办法是让所有值都成为派生值：

```js
let count = 0;
// ---cut---
let even = $derived(count % 2 === 0);
let odd = $derived(!even);
```

如果副作用不可避免，请改用 [`$effect`]($effect)。

### svelte_boundary_reset_onerror

```
A `<svelte:boundary>` `reset` function cannot be called while an error is still being handled
```

如果 [`<svelte:boundary>`](https://svelte.dev/docs/svelte/svelte-boundary) 带有 `onerror` 函数，它不能同步调用所提供的 `reset` 函数，因为此时边界仍处于错误状态。通常应在错误解决之后再调用 `reset()`。

如果可以在 `onerror` 回调中解决错误，那么至少也要等边界稳定后再调用 `reset()`，例如使用 [`tick`](https://svelte.dev/docs/svelte/lifecycle-hooks#tick)：

```svelte
<svelte:boundary onerror={async (error, reset) => {
	fixTheError();
	+++await tick();+++
	reset();
}}>

</svelte:boundary>
```

## 核心要点总结

- 副作用与派生值的创建位置受生命周期约束，`await` 之后通常不能创建。
- 键控 `each` 的键必须稳定，避免每次返回新数组。
- 副作用读写同一状态会导致循环执行，可用 `untrack` 或普通数组规避。
- `flushSync()` 不能在执行中的副作用内调用。
- 派生值计算期间禁止更新状态，应让相关值全部派生。
- 边界的 `onerror` 必须异步调用 `reset()`。

---

# <a id="doc-98-reference-generated-client-warnings"></a> 客户端警告

<!-- 本文件由 scripts/process-messages/index.js 自动生成，请勿直接编辑；此处为对应中文译文。 -->

<!-- This file is generated by scripts/process-messages/index.js. Do not edit! -->

### assignment_value_stale

```
Assignment to `%property%` property (%location%) will evaluate to the right-hand side, not the value of `%property%` following the assignment. This may result in unexpected behaviour.
```

先看下面这种情况……

```svelte
<script>
	let object = $state({ array: null });

	function add() {
		(object.array ??= []).push(object.array.length);
	}
</script>

<button onclick={add}>add</button>
<p>items: {JSON.stringify(object.items)}</p>
```

……第一次点击按钮时，被推入的数组是赋值语句右侧的 `[]`，但 `object.array` 的最终值是一个空的状态代理。因此，推入的值会被丢弃。

把它拆成两条语句即可修复：

```js
let object = { array: [0] };
// ---cut---
function add() {
	object.array ??= [];
	object.array.push(object.array.length);
}
```


### await_reactivity_loss

```
Detected reactivity loss when reading `%name%`. This happens when state is read in an async function after an earlier `await`
```

Svelte 基于信号的响应性，是通过追踪模板或 `$derived(...)` 表达式执行时读取了哪些状态来实现的。如果表达式中包含 `await`，Svelte 会对其进行转换，使 `await` _之后_读取的状态同样被追踪——换句话说，在下面这种情况中……

```js
let a = Promise.resolve(1);
let b = 2;
// ---cut---
let total = $derived(await a + b);
```

……`a` 和 `b` 都会被追踪，尽管在初次执行之后，`b` 只有在 `a` 兑现之后才会被读取。

这_不_适用于表达式内部“不可见”的 `await`。在下面这种情况中……

```js
let a = Promise.resolve(1);
let b = 2;
// ---cut---
async function sum() {
	return await a + b;
}

let total = $derived(await sum());
```

……`total` 将只依赖 `a`（它被立即读取），而不依赖 `b`（它没有被读取）。解决办法是把值传入函数：

```js
let a = Promise.resolve(1);
let b = 2;
// ---cut---
/**
 * @param {Promise<number>} a
 * @param {number} b
 */
async function sum(a, b) {
	return await a + b;
}

let total = $derived(await sum(a, b));
```

### await_waterfall

```
An async derived, `%name%` (%location%) was not read immediately after it resolved. This often indicates an unnecessary waterfall, which can slow down your app
```

在下面这种情况中……

```js
async function one() { return 1 }
async function two() { return 2 }
// ---cut---
let a = $derived(await one());
let b = $derived(await two());
```

……第二个 `$derived` 要等到第一个兑现之后才会创建。由于 `await two()` 并不依赖 `a` 的值，这种通常被称为“瀑布式请求”的延迟是不必要的。

（请注意，如果 `await one()` 和 `await two()` 的值之后发生变化，它们可以并发更新——瀑布式延迟只发生在派生值首次创建时。）

解决办法是先创建这些 Promise，_然后_再等待它们：

```js
async function one() { return 1 }
async function two() { return 2 }
// ---cut---
let aPromise = $derived(one());
let bPromise = $derived(two());

let a = $derived(await aPromise);
let b = $derived(await bPromise);
```

### binding_property_non_reactive

```
`%binding%` is binding to a non-reactive property
```

```
`%binding%` (%location%) is binding to a non-reactive property
```

### console_log_state

```
Your `console.%method%` contained `$state` proxies. Consider using `$inspect(...)` or `$state.snapshot(...)` instead
```

在输出[代理](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)时，浏览器开发者工具记录的是代理本身，而不是它所代表的值。对 Svelte 而言，`$state` 代理的“目标”可能与当前值并不相似，这容易让人困惑。

观察值随时间变化的最简单方式，是使用 [`$inspect`](/docs/svelte/$inspect) 符文。另外，如果只想一次性输出（例如在事件处理器内部），可以用 [`$state.snapshot`](/docs/svelte/$state#$state.snapshot) 获取当前值的快照。

### derived_inert

```
Reading a derived belonging to a now-destroyed effect may result in stale values
```

在副作用内部创建的 `$derived` 值，会在该副作用被销毁时停止更新。你应该在副作用之外，或在 `$effect.root` 内部创建这个派生值。

### event_handler_invalid

```
%handler% should be a function. Did you mean to %suggestion%?
```

### hydratable_missing_but_expected

```
Expected to find a hydratable with key `%key%` during hydration, but did not.
```

当你在客户端渲染了一个服务端并未渲染的 `hydratable` 时，就会出现这种情况；这意味着它被迫退回到在水合期间以阻塞方式运行其函数。这会影响性能，因为它会阻塞水合，直到异步工作完成。

```svelte
<script>
  import { hydratable } from 'svelte';

	if (BROWSER) {
		// bad! nothing can become interactive until this asynchronous work is done
		await hydratable('foo', get_slow_random_number);
	}
</script>
```

### hydration_attribute_changed

```
The `%attribute%` attribute on `%html%` changed its value between server and client renders. The client value, `%value%`, will be ignored in favour of the server value
```

某些属性（如 `<img>` 元素上的 `src`）在水合期间不会被修正，也就是说会保留服务端的值。因为更新这些属性可能导致图片被重新请求（对于 `<iframe>` 则是重新加载框架），即使它们指向的是同一资源。

要修复它，可以用 [`svelte-ignore`](basic-markup#Comments) 注释抑制该警告，或者确保该值在服务端与客户端保持一致。如果确实需要在水合时改变该值，可以这样强制更新：

```svelte
<script>
	let { src } = $props();

	if (typeof window !== 'undefined') {
		// stash the value...
		const initial = src;

		// unset it...
		src = undefined;

		$effect(() => {
			// ...and reset after we've mounted
			src = initial;
		});
	}
</script>

<img {src} />
```


### hydration_html_changed

```
The value of an `{@html ...}` block changed between server and client renders. The client value will be ignored in favour of the server value
```

```
The value of an `{@html ...}` block %location% changed between server and client renders. The client value will be ignored in favour of the server value
```

如果 `{@html ...}` 的值在服务端与客户端之间发生变化，它在水合期间不会被修正，也就是说会保留服务端的值。因为在水合期间进行变更检测开销较大，而且通常并无必要。

要修复它，可以用 [`svelte-ignore`](basic-markup#Comments) 注释抑制该警告，或者确保该值在服务端与客户端保持一致。如果确实需要在水合时改变该值，可以这样强制更新：

```svelte
<script>
	let { markup } = $props();

	if (typeof window !== 'undefined') {
		// stash the value...
		const initial = markup;

		// unset it...
		markup = undefined;

		$effect(() => {
			// ...and reset after we've mounted
			markup = initial;
		});
	}
</script>

{@html markup}
```

### hydration_mismatch

```
Hydration failed because the initial UI does not match what was rendered on the server
```

```
Hydration failed because the initial UI does not match what was rendered on the server. The error occurred near %location%
```

当 Svelte 在对服务端返回的 HTML 进行水合时遇到错误，就会抛出此警告。水合期间，Svelte 会遍历 DOM，并期待某种特定结构。如果实际结构不同（例如因为 HTML 不合法而被 DOM 修正过），Svelte 就会遇到问题，从而产生此警告。

在开发模式下，此错误之前通常还会出现一条 `console.error`，其中详细列出了有问题的 HTML，你需要修复它。

### invalid_raw_snippet_render

```
The `render` function passed to `createRawSnippet` should return HTML for a single element
```

### legacy_recursive_reactive_block

```
Detected a migrated `$:` reactive block in `%filename%` that both accesses and updates the same reactive value. This may cause recursive updates when converted to an `$effect`.
```

### lifecycle_double_unmount

```
Tried to unmount a component that was not mounted
```

### ownership_invalid_binding

```
%parent% passed property `%prop%` to %child% with `bind:`, but its parent component %owner% did not declare `%prop%` as a binding. Consider creating a binding between %owner% and %parent% (e.g. `bind:%prop%={...}` instead of `%prop%={...}`)
```

假设有 `GrandParent`、`Parent` 和 `Child` 三个组件。如果你写 `<GrandParent bind:value>`，在 `GrandParent` 内用 `<Parent {value} />` 传递变量（注意缺少 `bind:`），然后在 `Parent` 内写 `<Child bind:value>`，就会抛出此警告。

修复方法是使用 `bind:` 绑定该值，而不只是传递一个属性（即本例中应写成 `<Parent bind:value />`）。

### ownership_invalid_mutation

```
Mutating unbound props (`%name%`, at %location%) is strongly discouraged. Consider using `bind:%prop%={...}` in %parent% (or using a callback) instead
```

请看下面的代码：

```svelte
<!--- file: App.svelte --->
<script>
	import Child from './Child.svelte';
	let person = $state({ name: 'Florida', surname: 'Man' });
</script>

<Child {person} />
```

```svelte
<!--- file: Child.svelte --->
<script>
	let { person } = $props();
</script>

<input bind:value={person.name}>
<input bind:value={person.surname}>
```

`Child` 正在修改由 `App` 拥有的 `person`，但并没有被明确“授权”这样做。强烈不建议这种写法，因为它会让代码在规模变大后难以推理（“到底是谁修改了这个值？”），因此会抛出此警告。

要修复它，可以创建回调属性来传递变更，或者把 `person` 标记为 [`$bindable`]($bindable)。

### select_multiple_invalid_value

```
The `value` property of a `<select multiple>` element should be an array, but it received a non-array value. The selection will be kept as is.
```

使用 `<select multiple value={...}>` 时，Svelte 会遍历传给 `value` 的数组，把所有匹配的 `<option>` 标记为选中。如果 `value` 不是数组，Svelte 就会发出此警告，并保持当前选中项不变。

要抑制此警告，请确保 `value`：

- 是需要明确指定选中项时的数组
- 是 `null` 或 `undefined`，表示保持选中状态不变

### state_proxy_equality_mismatch

```
Reactive `$state(...)` proxies and the values they proxy have different identities. Because of this, comparisons with `%operator%` will produce unexpected results
```

`$state(...)` 会为传入的值创建一个[代理](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)。代理与原值的身份不同，这意味着相等性检查总会返回 `false`：

```svelte
<script>
	let value = { foo: 'bar' };
	let proxy = $state(value);

	value === proxy; // always false
</script>
```

要解决此问题，请确保比较的两个值要么都由 `$state(...)` 创建，要么都不是。注意，`$state.raw(...)` _不会_创建状态代理。

### svelte_boundary_reset_noop

```
A `<svelte:boundary>` `reset` function only resets the boundary the first time it is called
```

当渲染 [`<svelte:boundary>`](https://svelte.dev/docs/svelte/svelte-boundary) 的内容时发生错误，`onerror` 处理器会被调用，并接收该错误以及一个尝试重新渲染内容的 `reset` 函数。

这个 `reset` 函数只应调用一次，之后再调用便不再起作用——在下面这种情况中，`reset` 的引用被保存在边界之外，当 `<Contents />` 正在渲染时点击按钮，_不会_让内容重新渲染。

```svelte
<script>
	let reset;
</script>

<button onclick={reset}>reset</button>

<svelte:boundary onerror={(e, r) => (reset = r)}>
	<!-- contents -->

	{#snippet failed(e)}
		<p>oops! {e.message}</p>
	{/snippet}
</svelte:boundary>
```

### svelte_element_invalid_namespace

```
`<svelte:element this={'%tag%'}>` will be created without the SVG namespace. Add an `xmlns="http://www.w3.org/2000/svg"` attribute to this element or an ancestor `<svelte:element>`
```

关于命名空间的更多信息，请参阅 [`<svelte:element>`](/docs/svelte/svelte-element)。

### transition_slide_display

```
The `slide` transition does not work correctly for elements with `display: %value%`
```

[slide](/docs/svelte/svelte-transition#slide) 过渡通过对元素的 `height` 做动画来实现，这要求元素的 `display` 为 `block`、`flex` 或 `grid` 之类的值。它不适用于：

- `display: inline`（`<span>` 等元素的默认值），以及 `inline-block`、`inline-flex`、`inline-grid` 等变体
- `display: table` 和 `table-[name]`，它们是 `<table>`、`<tr>` 等元素的默认值
- `display: contents`

## 核心要点总结

- 在副作用或状态代理中直接操作数组时，注意引用与代理身份的差异。
- 含 `await` 的表达式会追踪其后的状态；若等待发生在函数内部，则需把值显式传入。
- 多个独立的派生值应先创建 Promise 再等待，避免瀑布式延迟。
- 水合期间不会修正 `src`、`{@html ...}` 等差异，应保持服务端与客户端一致。
- 绑定需要逐层传递 `bind:`，跨组件修改状态需使用回调属性或 `$bindable`。
- 边界的 `reset()` 只能调用一次；`slide` 过渡要求非行内 `display` 值。

---

# <a id="doc-98-reference-generated-compile-errors"></a> 编译错误

<!-- 本文件由 scripts/process-messages/index.js 自动生成，请勿直接编辑；此处为对应中文译文。 -->

本清单按错误代码逐一说明 Svelte 编译器在编译组件时可能抛出的错误。每个小节标题就是编译器输出中的错误代码，紧随其后的代码块原样保留了英文错误原文，便于你在控制台输出与文档之间对照定位；代码块之后的段落则解释错误的成因与修复方式。

阅读时请注意：本节内容按官方源码自动生成，覆盖编译器各阶段的关键错误。错误代码是稳定的标识符，不会随翻译改变；示例代码同样保持原样，只有说明文字被翻译。若你在升级框架版本后遇到新的错误代码，可以先在本清单中搜索该代码，快速找到对应解释。若你看到某个错误来自第三方库或构建插件，请先确认它是否确实由 Svelte 编译器产生，再按对应条目的建议检查模板、脚本或样式写法。


<!-- This file is generated by scripts/process-messages/index.js. Do not edit! -->

### animation_duplicate

```
An element can only have one 'animate' directive
```

### animation_invalid_placement

```
An element that uses the `animate:` directive must be the only child of a keyed `{#each ...}` block
```

### animation_missing_key

```
An element that uses the `animate:` directive must be the only child of a keyed `{#each ...}` block. Did you forget to add a key to your each block?
```

### attribute_contenteditable_dynamic

```
'contenteditable' attribute cannot be dynamic if element uses two-way binding
```

### attribute_contenteditable_missing

```
'contenteditable' attribute is required for textContent, innerHTML and innerText two-way bindings
```

### attribute_duplicate

```
Attributes need to be unique
```

### attribute_empty_shorthand

```
Attribute shorthand cannot be empty
```

### attribute_invalid_event_handler

```
Event attribute must be a JavaScript expression, not a string
```

### attribute_invalid_multiple

```
'multiple' attribute must be static if select uses two-way binding
```

### attribute_invalid_name

```
'%name%' is not a valid attribute name
```

### attribute_invalid_sequence_expression

```
Comma-separated expressions are not allowed as attribute/directive values in runes mode, unless wrapped in parentheses
```

属性值不能是由逗号分隔的多个表达式——换句话说，下面这种写法是不允许的：

```svelte
<div class={size, color}>...</div>
```

相反，请确保属性值只包含单个表达式。在上面这个例子中，代码很可能想表达的是后者（详见[class 文档](class)）：

```svelte
<div class={[size, color]}>...</div>
```

如果确实_需要_使用逗号运算符，请用括号把整个表达式序列括起来：

```svelte
<div class={(size, color)}>...</div>
```

注意，这样计算的结果只有 `color`，`size` 会被忽略。

### attribute_invalid_type

```
'type' attribute must be a static text value if input uses two-way binding
```

### attribute_unquoted_sequence

```
Attribute values containing `{...}` must be enclosed in quote marks, unless the value only contains the expression
```

### bind_group_invalid_expression

```
`bind:group` can only bind to an Identifier or MemberExpression
```

### bind_group_invalid_snippet_parameter

```
Cannot `bind:group` to a snippet parameter
```


### bind_invalid_expression

```
Can only bind to an Identifier or MemberExpression or a `{get, set}` pair
```

### bind_invalid_name

```
`bind:%name%` is not a valid binding
```

```
`bind:%name%` is not a valid binding. %explanation%
```

### bind_invalid_parens

```
`bind:%name%={get, set}` must not have surrounding parentheses
```

### bind_invalid_target

```
`bind:%name%` can only be used with %elements%
```

### bind_invalid_value

```
Can only bind to state or props
```

### bindable_invalid_location

```
`$bindable()` can only be used inside a `$props()` declaration
```

### block_duplicate_clause

```
%name% cannot appear more than once within a block
```

### block_invalid_continuation_placement

```
{:...} block is invalid at this position (did you forget to close the preceding element or block?)
```

### block_invalid_elseif

```
'elseif' should be 'else if'
```

### block_invalid_placement

```
{#%name% ...} block cannot be %location%
```

### block_unclosed

```
Block was left open
```

### block_unexpected_character

```
Expected a `%character%` character immediately following the opening bracket
```

### block_unexpected_close

```
Unexpected block closing tag
```

### component_invalid_directive

```
This type of directive is not valid on components
```

### const_tag_cycle

```
Cyclical dependency detected: %cycle%
```

### const_tag_invalid_expression

```
{@const ...} must consist of a single variable declaration
```

### const_tag_invalid_placement

```
`{@const}` must be the immediate child of `{#snippet}`, `{#if}`, `{:else if}`, `{:else}`, `{#each}`, `{:then}`, `{:catch}`, `<svelte:fragment>`, `<svelte:boundary>` or `<Component>`
```

### const_tag_invalid_reference

```
The `{@const %name% = ...}` declaration is not available in this snippet
```

下面的代码是错误的：

```svelte
<svelte:boundary>
    {@const foo = 'bar'}

    {#snippet failed()}
        {foo}
    {/snippet}
</svelte:boundary>
```

这里，`foo` 在 `failed` 内部不可用。`<svelte:boundary>` 内的顶层代码会成为隐式 `children` 片段的一部分，换句话说，上面的代码等价于：

```svelte
<svelte:boundary>
    {#snippet children()}
        {@const foo = 'bar'}
    {/snippet}

    {#snippet failed()}
        {foo}
    {/snippet}
</svelte:boundary>
```

组件也是如此：

```svelte
<Component>
    {@const foo = 'bar'}

    {#snippet someProp()}
        <!-- error -->
        {foo}
    {/snippet}
</Component>
```

### constant_assignment

```
Cannot assign to %thing%
```

### constant_binding

```
Cannot bind to %thing%
```

### css_empty_declaration

```
Declaration cannot be empty
```

### css_expected_identifier

```
Expected a valid CSS identifier
```

### css_global_block_invalid_combinator

```
A `:global` selector cannot follow a `%name%` combinator
```

### css_global_block_invalid_declaration

```
A top-level `:global {...}` block can only contain rules, not declarations
```

### css_global_block_invalid_list

```
A `:global` selector cannot be part of a selector list with entries that don't contain `:global`
```

下面的 CSS 是无效的：

```css
:global, x {
    y {
        color: red;
    }
}
```

这里把 `:global` 块（表示“其中的所有内容都不限定作用域”）与限定作用域的选择器（本例中的 `x`）混在了一起。因此无法把内部选择器（本例中的 `y`）转换成同时满足两种要求的形式。你必须把它拆成两个选择器：

```css
:global {
    y {
        color: red;
    }
}

x y {
    color: red;
}
```

### css_global_block_invalid_modifier

```
A `:global` selector cannot modify an existing selector
```

### css_global_block_invalid_modifier_start

```
A `:global` selector can only be modified if it is a descendant of other selectors
```

### css_global_block_invalid_placement

```
A `:global` selector cannot be inside a pseudoclass
```

### css_global_invalid_placement

```
`:global(...)` can be at the start or end of a selector sequence, but not in the middle
```

### css_global_invalid_selector

```
`:global(...)` must contain exactly one selector
```

### css_global_invalid_selector_list

```
`:global(...)` must not contain type or universal selectors when used in a compound selector
```

### css_nesting_selector_invalid_placement

```
Nesting selectors can only be used inside a rule or as the first selector inside a lone `:global(...)`
```

### css_selector_invalid

```
Invalid selector
```

### css_type_selector_invalid_placement

```
`:global(...)` must not be followed by a type selector
```

### debug_tag_invalid_arguments

```
{@debug ...} arguments must be identifiers, not arbitrary expressions
```

### declaration_duplicate

```
`%name%` has already been declared
```

### declaration_duplicate_module_import

```
Cannot declare a variable with the same name as an import from `<script module>`
```

### declaration_tag_invalid_type

```
Declaration tags must be `let` or `const` declarations
```

### declaration_tag_no_legacy_mode

```
Declaration tags cannot be used in legacy mode
```

### derived_invalid_export

```
Cannot export derived state from a module. To expose the current derived value, export a function returning its value
```

### directive_invalid_value

```
Directive value must be a JavaScript expression enclosed in curly braces
```

### directive_missing_name

```
`%type%` name cannot be empty
```

### dollar_binding_invalid

```
The $ name is reserved, and cannot be used for variables and imports
```

### dollar_prefix_invalid

```
The $ prefix is reserved, and cannot be used for variables and imports
```

### duplicate_class_field

```
`%name%` has already been declared
```

### each_item_invalid_assignment

```
Cannot reassign or bind to each block argument in runes mode. Use the array and index variables instead (e.g. `array[i] = value` instead of `entry = value`, or `bind:value={array[i]}` instead of `bind:value={entry}`)
```

在旧版模式中，可以重新赋值或绑定 `each` 块的参数本身：

```svelte
<script>
	let array = [1, 2, 3];
</script>

{#each array as entry}
	<!-- reassignment -->
	<button on:click={() => entry = 4}>change</button>

	<!-- binding -->
	<input bind:value={entry}>
{/each}
```

实践证明这种写法容易出问题且行为不可预测，尤其是在处理派生值（如 `array.map(...)`）时，因此在符文模式中被禁止。你可以改用索引来达到相同的结果：

```svelte
<script>
	let array = $state([1, 2, 3]);
</script>

{#each array as entry, i}
	<!-- reassignment -->
	<button onclick={() => array[i] = 4}>change</button>

	<!-- binding -->
	<input bind:value={array[i]}>
{/each}
```

### each_key_without_as

```
An `{#each ...}` block without an `as` clause cannot have a key
```

### effect_invalid_placement

```
`$effect()` can only be used as an expression statement
```

### element_invalid_closing_tag

```
`</%name%>` attempted to close an element that was not open
```

### element_invalid_closing_tag_autoclosed

```
`</%name%>` attempted to close element that was already automatically closed by `<%reason%>` (cannot nest `<%reason%>` inside `<%name%>`)
```

### element_unclosed

```
`<%name%>` was left open
```

### event_handler_invalid_component_modifier

```
Event modifiers other than 'once' can only be used on DOM elements
```

### event_handler_invalid_modifier

```
Valid event modifiers are %list%
```

### event_handler_invalid_modifier_combination

```
The '%modifier1%' and '%modifier2%' modifiers cannot be used together
```

### expected_attribute_value

```
Expected attribute value
```

### expected_block_type

```
Expected 'if', 'each', 'await', 'key' or 'snippet'
```

### expected_identifier

```
Expected an identifier
```

### expected_pattern

```
Expected identifier or destructure pattern
```

### expected_tag

```
Expected 'html', 'render', 'attach', 'const', or 'debug'
```

### expected_token

```
Expected token %token%
```

### expected_whitespace

```
Expected whitespace
```

### experimental_async

```
Cannot use `await` in deriveds and template expressions, or at the top level of a component, unless the `experimental.async` compiler option is `true`
```

### export_undefined

```
`%name%` is not defined
```

### global_reference_invalid

```
`%name%` is an illegal variable name. To reference a global variable called `%name%`, use `globalThis.%name%`
```

### host_invalid_placement

```
`$host()` can only be used inside custom element component instances
```

### illegal_await_expression

```
`use:`, `transition:` and `animate:` directives, attachments and bindings do not support await expressions
```


### illegal_element_attribute

```
`<%name%>` does not support non-event attributes or spread attributes
```

### import_svelte_internal_forbidden

```
Imports of `svelte/internal/*` are forbidden. It contains private runtime code which is subject to change without notice. If you're importing from `svelte/internal/*` to work around a limitation of Svelte, please open an issue at https://github.com/sveltejs/svelte and explain your use case
```

### incompatible_with_custom_renderer

```
%message% is not compatible with `customRenderer`
```

### inspect_invalid_placement

```
`$inspect(...)` can only be used as a standalone statement or template expression
```

### inspect_trace_generator

```
`$inspect.trace(...)` cannot be used inside a generator function
```

### inspect_trace_invalid_placement

```
`$inspect.trace(...)` must be the first statement of a function body
```

### invalid_arguments_usage

```
The arguments keyword cannot be used within the template or at the top level of a component
```

### js_parse_error

```
%message%
```

### legacy_await_invalid

```
Cannot use `await` in deriveds and template expressions, or at the top level of a component, unless in runes mode
```

### legacy_export_invalid

```
Cannot use `export let` in runes mode — use `$props()` instead
```

### legacy_props_invalid

```
Cannot use `$$props` in runes mode
```

### legacy_reactive_statement_invalid

```
`$:` is not allowed in runes mode, use `$derived` or `$effect` instead
```

### legacy_rest_props_invalid

```
Cannot use `$$restProps` in runes mode
```

### let_directive_invalid_placement

```
`let:` directive at invalid position
```

### let_directive_snippet_conflict

```
Cannot use `let:` directives on a component that has a `children` snippet. Use snippet parameters instead (e.g. `{#snippet children({ %name% })}`)
```

### mixed_event_handler_syntaxes

```
Mixing old (on:%name%) and new syntaxes for event handling is not allowed. Use only the on%name% syntax
```

### module_illegal_default_export

```
A component cannot have a default export
```

### node_invalid_placement

```
%message%. The browser will 'repair' the HTML (by moving, removing, or inserting elements) which breaks Svelte's assumptions about the structure of your components.
```

HTML 限制了某些元素可以出现的位置。如果违反这些限制，浏览器会“修复”HTML，从而破坏 Svelte 对组件结构的假设。例如：

- `<p>hello <div>world</div></p>` 会变成 `<p>hello </p><div>world</div><p></p>`（因为 `<p>` 不能包含块级元素，`<div>` 会自动闭合 `<p>`）
- `<option><div>option a</div></option>` 会变成 `<option>option a</option>`（`<div>` 会被移除）
- `<table><tr><td>cell</td></tr></table>` 会变成 `<table><tbody><tr><td>cell</td></tr></tbody></table>`（会自动插入 `<tbody>`）

### options_invalid_value

```
Invalid compiler option: %details%
```

### options_removed

```
Invalid compiler option: %details%
```

### options_unrecognised

```
Unrecognised compiler option %keypath%
```

### props_duplicate

```
Cannot use `%rune%()` more than once
```

### props_id_invalid_placement

```
`$props.id()` can only be used at the top level of components as a variable declaration initializer
```

### props_illegal_name

```
Declaring or accessing a prop starting with `$$` is illegal (they are reserved for Svelte internals)
```

### props_invalid_identifier

```
`$props()` can only be used with an object destructuring pattern
```

### props_invalid_pattern

```
`$props()` assignment must not contain nested properties or computed keys
```

### props_invalid_placement

```
`$props()` can only be used at the top level of components as a variable declaration initializer
```

### reactive_declaration_cycle

```
Cyclical dependency detected: %cycle%
```

### render_tag_invalid_expression

```
`{@render ...}` tags can only contain call expressions
```

### render_tag_invalid_spread_argument

```
cannot use spread arguments in `{@render ...}` tags
```

### rune_invalid_arguments

```
`%rune%` cannot be called with arguments
```

### rune_invalid_arguments_length

```
`%rune%` must be called with %args%
```

### rune_invalid_computed_property

```
Cannot access a computed property of a rune
```

### rune_invalid_name

```
`%name%` is not a valid rune
```

### rune_invalid_spread

```
`%rune%` cannot be called with a spread argument
```

### rune_invalid_usage

```
Cannot use `%rune%` rune in non-runes mode
```

### rune_missing_parentheses

```
Cannot use rune without parentheses
```

符文是关键字而不是值——不能把它们赋给变量或传给函数，只能调用。因此，不加括号地引用符文是错误的……

```js
let count = $state;
```

……无论它是像 `$state` 这样的符文，还是通过属性访问的符文（如 `$derived.by`）。请补上括号以及符文所需的参数：

```js
let count = $state(0);
```

### rune_removed

```
The `%name%` rune has been removed
```

### rune_renamed

```
`%name%` is now `%replacement%`
```

### runes_mode_invalid_import

```
%name% cannot be used in runes mode
```

### script_duplicate

```
A component can have a single top-level `<script>` element and/or a single top-level `<script module>` element
```

### script_invalid_attribute_value

```
If the `%name%` attribute is supplied, it must be a boolean attribute
```

### script_invalid_context

```
If the context attribute is supplied, its value must be "module"
```

### script_reserved_attribute

```
The `%name%` attribute is reserved and cannot be used
```

### slot_attribute_duplicate

```
Duplicate slot name '%name%' in <%component%>
```

### slot_attribute_invalid

```
slot attribute must be a static value
```

### slot_attribute_invalid_placement

```
Element with a slot='...' attribute must be a child of a component or a descendant of a custom element
```

### slot_default_duplicate

```
Found default slot content alongside an explicit slot="default"
```

### slot_element_invalid_attribute

```
`<slot>` can only receive attributes and (optionally) let directives
```

### slot_element_invalid_name

```
slot attribute must be a static value
```

### slot_element_invalid_name_default

```
`default` is a reserved word — it cannot be used as a slot name
```

### slot_snippet_conflict

```
Cannot use `<slot>` syntax and `{@render ...}` tags in the same component. Migrate towards `{@render ...}` tags completely
```

### snippet_conflict

```
Cannot use explicit children snippet at the same time as implicit children content. Remove either the non-whitespace content or the children snippet block
```

### snippet_invalid_export

```
An exported snippet can only reference things declared in a `<script module>`, or other exportable snippets
```

可以从 `<script module>` 块中导出片段，但前提是该片段不引用非模块级 `<script>` 中定义的任何内容。例如下面这样做是不行的……

```svelte
<script module>
	export { greeting };
</script>

<script>
	let message = 'hello';
</script>

{#snippet greeting(name)}
	<p>{message} {name}!</p>
{/snippet}
```

……因为 `greeting` 引用了在第二个 `<script>` 中定义的 `message`。

### snippet_invalid_rest_parameter

```
Snippets do not support rest parameters; use an array instead
```

### snippet_parameter_assignment

```
Cannot reassign or bind to snippet parameter
```

### snippet_shadowing_prop

```
This snippet is shadowing the prop `%prop%` with the same name
```

### state_field_duplicate

```
`%name%` has already been declared on this class
```

对使用 `$state` 或 `$derived` 符文的类字段赋值，会被视为_状态字段声明_。这种声明可以出现在类体中……

```js
class Counter {
	count = $state(0);
}
```

……也可以出现在构造函数内部……

```js
class Counter {
	constructor() {
		this.count = $state(0);
	}
}
```

……但只能出现一次。

### state_field_invalid_assignment

```
Cannot assign to a state field before its declaration
```

### state_invalid_export

```
Cannot export state from a module if it is reassigned. Either export a function returning the state value or only mutate the state value's properties
```

### state_invalid_placement

```
`%rune%(...)` can only be used as a variable declaration initializer, a class field declaration, or the first assignment to a class field at the top level of the constructor.
```

### store_invalid_scoped_subscription

```
Cannot subscribe to stores that are not declared at the top level of the component
```

### store_invalid_subscription

```
Cannot reference store value inside `<script module>`
```


### store_invalid_subscription_module

```
Cannot reference store value outside a `.svelte` file
```

只有 `.svelte` 文件中才能用 `$` 前缀引用存储的值，因为 Svelte 可以在组件挂载时自动建立订阅、卸载时自动取消订阅。建议改用符文。

### style_directive_invalid_modifier

```
`style:` directive can only use the `important` modifier
```

### style_duplicate

```
A component can have a single top-level `<style>` element
```

### svelte_body_illegal_attribute

```
`<svelte:body>` does not support non-event attributes or spread attributes
```

### svelte_boundary_invalid_attribute

```
Valid attributes on `<svelte:boundary>` are `onerror` and `failed`
```

### svelte_boundary_invalid_attribute_value

```
Attribute value must be a non-string expression
```

### svelte_component_invalid_this

```
Invalid component definition — must be an `{expression}`
```

### svelte_component_missing_this

```
`<svelte:component>` must have a 'this' attribute
```

### svelte_element_missing_this

```
`<svelte:element>` must have a 'this' attribute with a value
```

### svelte_fragment_invalid_attribute

```
`<svelte:fragment>` can only have a slot attribute and (optionally) a let: directive
```

### svelte_fragment_invalid_placement

```
`<svelte:fragment>` must be the direct child of a component
```

### svelte_head_illegal_attribute

```
`<svelte:head>` cannot have attributes nor directives
```

### svelte_meta_duplicate

```
A component can only have one `<%name%>` element
```

### svelte_meta_invalid_content

```
<%name%> cannot have children
```

### svelte_meta_invalid_placement

```
`<%name%>` tags cannot be inside elements or blocks
```

### svelte_meta_invalid_tag

```
Valid `<svelte:...>` tag names are %list%
```

### svelte_options_customrenderer_disabled

```
`customRenderer` cannot be set in `<svelte:options>` unless the `experimental.customRenderer` compiler option is enabled
```

### svelte_options_deprecated_tag

```
"tag" option is deprecated — use "customElement" instead
```

### svelte_options_invalid_attribute

```
`<svelte:options>` can only receive static attributes
```

### svelte_options_invalid_attribute_value

```
Value must be %list%, if specified
```

### svelte_options_invalid_customelement

```
"customElement" must be a string literal defining a valid custom element name or an object of the form { tag?: string; shadow?: "open" | "none" | `ShadowRootInit`; props?: { [key: string]: { attribute?: string; reflect?: boolean; type: .. } } }
```

### svelte_options_invalid_customelement_props

```
"props" must be a statically analyzable object literal of the form "{ [key: string]: { attribute?: string; reflect?: boolean; type?: "String" | "Boolean" | "Number" | "Array" | "Object" }"
```

### svelte_options_invalid_customelement_shadow

```
"shadow" must be either "open", "none" or `ShadowRootInit` object.
```

关于合法的影子根构造器选项，请参阅 https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow#options

### svelte_options_invalid_tagname

```
Tag name must be lowercase and hyphenated
```

关于合法的标签名，请参阅 https://html.spec.whatwg.org/multipage/custom-elements.html#valid-custom-element-name

### svelte_options_reserved_tagname

```
Tag name is reserved
```

关于合法的标签名，请参阅 https://html.spec.whatwg.org/multipage/custom-elements.html#valid-custom-element-name

### svelte_options_unknown_attribute

```
`<svelte:options>` unknown attribute '%name%'
```

### svelte_self_invalid_placement

```
`<svelte:self>` components can only exist inside `{#if}` blocks, `{#each}` blocks, `{#snippet}` blocks or slots passed to components
```

### tag_invalid_name

```
Expected a valid element or component name. Components must have a valid variable name or dot notation expression
```

### tag_invalid_placement

```
{@%name% ...} tag cannot be %location%
```

### textarea_invalid_content

```
A `<textarea>` can have either a value attribute or (equivalently) child content, but not both
```

### title_illegal_attribute

```
`<title>` cannot have attributes nor directives
```

### title_invalid_content

```
`<title>` can only contain text and {tags}
```

### transition_conflict

```
Cannot use `%type%:` alongside existing `%existing%:` directive
```

### transition_duplicate

```
Cannot use multiple `%type%:` directives on a single element
```

### transition_invalid_modifier

```
Invalid transition modifier `%modifier%`. Valid modifiers are `local` and `global`
```

### typescript_invalid_feature

```
TypeScript language features like %feature% are not natively supported, and their use is generally discouraged. Outside of `<script>` tags, these features are not supported. For use within `<script>` tags, you will need to use a preprocessor to convert it to JavaScript before it gets passed to the Svelte compiler. If you are using `vitePreprocess`, make sure to specifically enable preprocessing script tags (`vitePreprocess({ script: true })`)
```

### unexpected_eof

```
Unexpected end of input
```

### unexpected_reserved_word

```
'%word%' is a reserved word in JavaScript and cannot be used here
```

### unterminated_string_constant

```
Unterminated string constant
```

### void_element_invalid_content

```
Void elements cannot have children or closing tags
```

## 核心要点总结

- 属性值只能包含单个表达式，逗号序列需用括号包裹。
- 边界内顶层代码属于隐式 `children` 片段，其中定义的变量在 `failed` 中不可用。
- `:global` 块不能与限定作用域的选择器混用，需要拆分为两个选择器。
- 符文必须带括号调用，不能作为值传递。
- 从模块脚本导出的片段不能引用实例脚本中的变量。
- 本清单中的代码示例与错误原文均保持英文原样，方便与实际报错逐字比对。
- 排查问题时先定位错误代码，再阅读对应说明并对照示例修改模板、脚本或样式。

---

# <a id="doc-98-reference-generated-compile-warnings"></a> 编译警告

<!-- 本文件由 scripts/process-messages/index.js 自动生成，请勿直接编辑；此处为对应中文译文。 -->

<!-- This file is generated by scripts/process-messages/index.js. Do not edit! -->

### a11y_accesskey

```
Avoid using accesskey
```

禁止在元素上使用 `accesskey`。快捷访问键是 HTML 属性，允许开发者为元素指定键盘快捷键。但这些快捷键与屏幕阅读器及纯键盘用户使用的键盘命令可能不一致，从而造成无障碍访问方面的麻烦。为避免这类问题，不应使用快捷访问键。

<!-- prettier-ignore -->
```svelte
<!-- A11y: Avoid using accesskey -->
<div accesskey="z"></div>
```

### a11y_aria_activedescendant_has_tabindex

```
An element with an aria-activedescendant attribute should have a tabindex value
```

带有 `aria-activedescendant` 的元素必须可通过 Tab 键聚焦，因此它要么本身具有 `tabindex`，要么显式声明 `tabindex` 属性。

```svelte
<!-- A11y: Elements with attribute aria-activedescendant should have tabindex value -->
<div aria-activedescendant="some-id"></div>
```

### a11y_aria_attributes

```
`<%name%>` should not have aria-* attributes
```

某些保留的 DOM 元素不支持 ARIA 角色、状态和属性，这通常是因为它们不可见，例如 `meta`、`html`、`script`、`style`。此规则强制要求这些 DOM 元素不得包含 `aria-*` 属性。

```svelte
<!-- A11y: <meta> should not have aria-* attributes -->
<meta aria-hidden="false" />
```

### a11y_autocomplete_valid

```
'%value%' is an invalid value for 'autocomplete' on `<input type="%type%">`
```

### a11y_autofocus

```
Avoid using autofocus
```

禁止在元素上使用 `autofocus`。自动聚焦元素会给视力正常和视力受损的用户都带来可用性问题。

```svelte
<!-- A11y: Avoid using autofocus -->
<input autofocus />
```


### a11y_click_events_have_key_events

```
Visible, non-interactive element `<%element%>` with a click event must be accompanied by a keyboard event handler. Consider whether an interactive element such as `<button type="button">` or `<a>` might be more appropriate
```

强制要求带有 `onclick` 事件的可见非交互元素同时提供键盘事件处理器。

用户应首先考虑使用交互元素是否更合适：例如执行操作时使用 `<button type="button">`，导航时使用 `<a>` 元素。这些元素语义更明确，并且内置了按键处理。例如，`Space` 和 `Enter` 会触发 `<button>`，而 `Enter` 会触发 `<a>` 元素。

如果确实需要非交互元素，那么 `onclick` 应搭配 `onkeyup` 或 `onkeydown` 处理器，让用户能通过键盘执行等价操作。为了让用户能够触发按键，还需要通过 [`tabindex`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex) 使该元素可获得焦点。虽然使用 `onkeypress` 处理器也能抑制此警告，但请注意 `keypress` 事件已被弃用。

```svelte
<!-- A11y: visible, non-interactive elements with an onclick event must be accompanied by a keyboard event handler. -->
<div onclick={() => {}}></div>
```

为键盘操作编写代码非常重要，这关系到无法使用鼠标的身体残障用户、辅助技术的兼容性以及屏幕阅读器用户。

### a11y_consider_explicit_label

```
Buttons and links should either contain text or have an `aria-label`, `aria-labelledby` or `title` attribute
```

### a11y_distracting_elements

```
Avoid `<%name%>` elements
```

强制要求不使用会造成视觉干扰的元素。这类元素可能给视力受损用户带来无障碍访问问题，而且通常已被弃用，应避免使用。

以下元素会造成视觉干扰：`<marquee>` 和 `<blink>`。

```svelte
<!-- A11y: Avoid <marquee> elements -->
<marquee></marquee>
```

### a11y_figcaption_index

```
`<figcaption>` must be first or last child of `<figure>`
```

### a11y_figcaption_parent

```
`<figcaption>` must be an immediate child of `<figure>`
```

强制要求某些 DOM 元素具有正确的结构。

```svelte
<!-- A11y: <figcaption> must be an immediate child of <figure> -->
<div>
	<figcaption>Image caption</figcaption>
</div>
```

### a11y_hidden

```
`<%name%>` element should not be hidden
```

某些 DOM 元素有助于屏幕阅读器导航，不应被隐藏。

<!-- prettier-ignore -->
```svelte
<!-- A11y: <h2> element should not be hidden -->
<h2 aria-hidden="true">invisible header</h2>
```

### a11y_img_redundant_alt

```
Screenreaders already announce `<img>` elements as an image
```

强制要求 `img` 的 `alt` 属性不包含 image、picture 或 photo 这几个词。屏幕阅读器已经会把 `img` 元素播报为图片，因此无须再使用_image_、_photo_ 或 _picture_ 之类的词。

```svelte
<img src="foo" alt="Foo eating a sandwich." />

<!-- aria-hidden, won't be announced by screen reader -->
<img src="bar" aria-hidden="true" alt="Picture of me taking a photo of an image" />

<!-- A11y: Screen readers already announce <img> elements as an image. -->
<img src="foo" alt="Photo of foo being weird." />

<!-- A11y: Screen readers already announce <img> elements as an image. -->
<img src="bar" alt="Image of me at a bar!" />

<!-- A11y: Screen readers already announce <img> elements as an image. -->
<img src="foo" alt="Picture of baz fixing a bug." />
```

### a11y_incorrect_aria_attribute_type

```
The value of '%attribute%' must be a %type%
```

强制要求 ARIA 属性使用正确类型的值。例如，`aria-hidden`
只应接收布尔值。

```svelte
<!-- A11y: The value of 'aria-hidden' must be exactly one of true or false -->
<div aria-hidden="yes"></div>
```

### a11y_incorrect_aria_attribute_type_boolean

```
The value of '%attribute%' must be either 'true' or 'false'. It cannot be empty
```

### a11y_incorrect_aria_attribute_type_id

```
The value of '%attribute%' must be a string that represents a DOM element ID
```

### a11y_incorrect_aria_attribute_type_idlist

```
The value of '%attribute%' must be a space-separated list of strings that represent DOM element IDs
```

### a11y_incorrect_aria_attribute_type_integer

```
The value of '%attribute%' must be an integer
```

### a11y_incorrect_aria_attribute_type_token

```
The value of '%attribute%' must be exactly one of %values%
```

### a11y_incorrect_aria_attribute_type_tokenlist

```
The value of '%attribute%' must be a space-separated list of one or more of %values%
```

### a11y_incorrect_aria_attribute_type_tristate

```
The value of '%attribute%' must be exactly one of true, false, or mixed
```

### a11y_interactive_supports_focus

```
Elements with the '%role%' interactive role must have a tabindex value
```

强制要求具有交互角色和交互处理器（鼠标或按键）的元素可获得焦点或可通过 Tab 键聚焦。

```svelte
<!-- A11y: Elements with the 'button' interactive role must have a tabindex value. -->
<div role="button" onkeypress={() => {}} />
```

### a11y_invalid_attribute

```
'%href_value%' is not a valid %href_attribute% attribute
```

强制要求对无障碍访问重要的属性具有有效值。例如，`href` 不应为空、为 `'#'` 或为 `javascript:`。

```svelte
<!-- A11y: '' is not a valid href attribute -->
<a href="">invalid</a>
```

### a11y_label_has_associated_control

```
A form label must be associated with a control
```

强制要求 `label` 标签包含文本标签并关联一个控件。

将标签与控件关联的推荐方式有两种：

- 用 `label` 标签包裹控件。
- 给 `label` 添加 `for` 属性，并把它设为页面上某个输入控件的 ID。

```svelte
<label for="id">B</label>

<label>C <input type="text" /></label>

<!-- A11y: A form label must be associated with a control. -->
<label>A</label>
```

### a11y_media_has_caption

```
`<video>` elements must have a `<track kind="captions">`
```

为媒体提供字幕对聋人用户理解内容至关重要。字幕应转写或翻译对话、音效、相关音乐提示以及其他相关音频信息。这不仅对无障碍访问很重要，在媒体不可用时对所有用户也有帮助（类似于图片无法加载时的 `alt` 文本）。

字幕应包含理解相应媒体所需的所有重要且相关的信息。这可能意味着字幕与媒体内容中的对话并非一一对应。不过，对于带有 `muted` 属性的视频组件，字幕并非必需。

```svelte
<video><track kind="captions" /></video>

<audio muted></audio>

<!-- A11y: Media elements must have a <track kind=\"captions\"> -->
<video></video>

<!-- A11y: Media elements must have a <track kind=\"captions\"> -->
<video><track /></video>
```

### a11y_misplaced_role

```
`<%name%>` should not have role attribute
```

某些保留的 DOM 元素不支持 ARIA 角色、状态和属性，这通常是因为它们不可见，例如 `meta`、`html`、`script`、`style`。此规则强制要求这些 DOM 元素不得包含 `role` 属性。

```svelte
<!-- A11y: <meta> should not have role attribute -->
<meta role="tooltip" />
```

### a11y_misplaced_scope

```
The scope attribute should only be used with `<th>` elements
```

`scope` 属性只应用在 `<th>` 元素上。

<!-- prettier-ignore -->
```svelte
<!-- A11y: The scope attribute should only be used with <th> elements -->
<div scope="row" />
```

### a11y_missing_attribute

```
`<%name%>` element should have %article% %sequence% attribute
```

强制要求元素上存在无障碍访问所需的属性。这包括以下检查：

- `<a>` 应具有 href（除非它是[片段定义标签](https://github.com/sveltejs/svelte/issues/4697)）
- `<area>` 应具有 alt、aria-label 或 aria-labelledby
- `<html>` 应具有 lang
- `<iframe>` 应具有 title
- `<img>` 应具有 alt
- `<object>` 应具有 title、aria-label 或 aria-labelledby
- `<input type="image">` 应具有 alt、aria-label 或 aria-labelledby

```svelte
<!-- A11y: <input type=\"image\"> element should have an alt, aria-label or aria-labelledby attribute -->
<input type="image" />

<!-- A11y: <html> element should have a lang attribute -->
<html></html>

<!-- A11y: <a> element should have an href attribute -->
<a>text</a>
```

### a11y_missing_content

```
`<%name%>` element should contain text
```

强制要求标题元素（`h1`、`h2` 等）和锚点具有内容，并且这些内容能够被屏幕阅读器访问

```svelte
<!-- A11y: <a> element should have child content -->
<a href="/foo"></a>

<!-- A11y: <h1> element should have child content -->
<h1></h1>
```

### a11y_mouse_events_have_key_events

```
'%event%' event must be accompanied by '%accompanied_by%' event
```

强制要求 `onmouseover` 和 `onmouseout` 分别搭配 `onfocus`（或 `onfocusin`）和 `onblur`（或 `onfocusout`）。这有助于确保由这些鼠标事件触发的功能同样能被键盘用户使用。

```svelte
<!-- A11y: onmouseover must be accompanied by onfocus -->
<div onmouseover={handleMouseover} />

<!-- A11y: onmouseout must be accompanied by onblur -->
<div onmouseout={handleMouseout} />
```

### a11y_no_abstract_role

```
Abstract role '%role%' is forbidden
```

### a11y_no_interactive_element_to_noninteractive_role

```
`<%element%>` cannot have role '%role%'
```

不应使用 [WAI-ARIA](https://www.w3.org/TR/wai-aria-1.1/#usage_intro) 角色把交互元素转换为非交互元素。非交互 ARIA 角色包括 `article`、`banner`、`complementary`、`img`、`listitem`、`main`、`region` 和 `tooltip`。

```svelte
<!-- A11y: <textarea> cannot have role 'listitem' -->
<textarea role="listitem"></textarea>
```


### a11y_no_noninteractive_element_interactions

```
Non-interactive element `<%element%>` should not be assigned mouse or keyboard event listeners
```

非交互元素不支持事件处理器（鼠标与键盘处理器）。非交互元素包括 `<main>`、`<area>`、`<h1>`（以及 `<h2>` 等）、`<p>`、`<img>`、`<li>`、`<ul>` 和 `<ol>`。非交互的 [WAI-ARIA 角色](https://www.w3.org/TR/wai-aria-1.1/#usage_intro)包括 `article`、`banner`、`complementary`、`img`、`listitem`、`main`、`region` 和 `tooltip`。

```sv
<!-- `A11y: Non-interactive element <li> should not be assigned mouse or keyboard event listeners.` -->
<li onclick={() => {}}></li>

<!-- `A11y: Non-interactive element <div> should not be assigned mouse or keyboard event listeners.` -->
<div role="listitem" onclick={() => {}}></div>
```

### a11y_no_noninteractive_element_to_interactive_role

```
Non-interactive element `<%element%>` cannot have interactive role '%role%'
```

不应使用 [WAI-ARIA](https://www.w3.org/TR/wai-aria-1.1/#usage_intro) 角色把非交互元素转换为交互元素。交互 ARIA 角色包括 `button`、`link`、`checkbox`、`menuitem`、`menuitemcheckbox`、`menuitemradio`、`option`、`radio`、`searchbox`、`switch` 和 `textbox`。

```svelte
<!-- A11y: Non-interactive element <h3> cannot have interactive role 'searchbox' -->
<h3 role="searchbox">Button</h3>
```

### a11y_no_noninteractive_tabindex

```
noninteractive element cannot have nonnegative tabIndex value
```

Tab 键导航应仅限于页面上可交互的元素。

<!-- prettier-ignore -->
```svelte
<!-- A11y: noninteractive element cannot have nonnegative tabIndex value -->
<div tabindex="0"></div>
```

### a11y_no_redundant_roles

```
Redundant role '%role%'
```

某些 HTML 元素具有默认的 ARIA 角色。为这些元素再指定一个浏览器已设置的角色[不起任何作用](https://www.w3.org/TR/using-aria/#aria-does-nothing)，属于冗余写法。

```svelte
<!-- A11y: Redundant role 'button' -->
<button role="button">...</button>

<!-- A11y: Redundant role 'img' -->
<img role="img" src="foo.jpg" />
```

### a11y_no_static_element_interactions

```
`<%element%>` with a %handler% handler must have an ARIA role
```

像 `<div>` 这样带有 `click` 等交互处理器的元素必须具有 ARIA 角色。

<!-- prettier-ignore -->
```svelte
<!-- A11y: <div> with click handler must have an ARIA role -->
<div onclick={() => ''}></div>
```

### a11y_positive_tabindex

```
Avoid tabindex values above zero
```

避免使用正数 `tabindex` 值。这会让元素脱离预期的 Tab 顺序，给键盘用户造成困惑。

<!-- prettier-ignore -->
```svelte
<!-- A11y: avoid tabindex values above zero -->
<div tabindex="1"></div>
```

### a11y_role_has_required_aria_props

```
Elements with the ARIA role "%role%" must have the following attributes defined: %props%
```

带有 ARIA 角色的元素必须具备该角色要求的所有属性。

```svelte
<!-- A11y: A11y: Elements with the ARIA role "checkbox" must have the following attributes defined: "aria-checked" -->
<span role="checkbox" aria-labelledby="foo" tabindex="0"></span>
```

### a11y_role_supports_aria_props

```
The attribute '%attribute%' is not supported by the role '%role%'
```

定义了显式或隐式角色的元素，只能包含该角色支持的 `aria-*` 属性。

```svelte
<!-- A11y: The attribute 'aria-multiline' is not supported by the role 'link'. -->
<div role="link" aria-multiline></div>

<!-- A11y: The attribute 'aria-required' is not supported by the role 'listitem'. This role is implicit on the element <li>. -->
<li aria-required></li>
```

### a11y_role_supports_aria_props_implicit

```
The attribute '%attribute%' is not supported by the role '%role%'. This role is implicit on the element `<%name%>`
```

定义了显式或隐式角色的元素，只能包含该角色支持的 `aria-*` 属性。

```svelte
<!-- A11y: The attribute 'aria-multiline' is not supported by the role 'link'. -->
<div role="link" aria-multiline></div>

<!-- A11y: The attribute 'aria-required' is not supported by the role 'listitem'. This role is implicit on the element <li>. -->
<li aria-required></li>
```

### a11y_unknown_aria_attribute

```
Unknown aria attribute 'aria-%attribute%'
```

```
Unknown aria attribute 'aria-%attribute%'. Did you mean '%suggestion%'?
```

强制要求只使用已知的 ARIA 属性。此规则依据 [WAI-ARIA 状态与属性规范](https://www.w3.org/WAI/PF/aria-1.1/states_and_properties)。

```svelte
<!-- A11y: Unknown aria attribute 'aria-labeledby' (did you mean 'labelledby'?) -->
<input type="image" aria-labeledby="foo" />
```

### a11y_unknown_role

```
Unknown role '%role%'
```

```
Unknown role '%role%'. Did you mean '%suggestion%'?
```

带有 ARIA 角色的元素必须使用有效且非抽象的 ARIA 角色。角色定义可参考 [WAI-ARIA](https://www.w3.org/TR/wai-aria/#role_definitions) 网站。

<!-- prettier-ignore -->
```svelte
<!-- A11y: Unknown role 'toooltip' (did you mean 'tooltip'?) -->
<div role="toooltip"></div>
```

### attribute_avoid_is

```
The "is" attribute is not supported cross-browser and should be avoided
```

### attribute_global_event_reference

```
You are referencing `globalThis.%name%`. Did you forget to declare a variable with that name?
```

### attribute_illegal_colon

```
Attributes should not contain ':' characters to prevent ambiguity with Svelte directives
```

### attribute_invalid_property_name

```
'%wrong%' is not a valid HTML attribute. Did you mean '%right%'?
```

### attribute_quoted

```
Quoted attributes on components and custom elements will be stringified in a future version of Svelte. If this isn't what you want, remove the quotes
```

### bidirectional_control_characters

```
A bidirectional control character was detected in your code. These characters can be used to alter the visual direction of your code and could have unintended consequences
```

双向控制字符可以改变文本的显示方向。例如，通过控制字符，你可以让 `defabc` 看起来像 `abcdef`。因此，如果你在不知情的情况下复制粘贴了含有这些控制字符的代码，它们可能会以非预期的方式改变代码行为。更多信息请参阅 [trojansource.codes](https://trojansource.codes/)。

### bind_invalid_each_rest

```
The rest operator (...) will create a new object and binding '%name%' with the original object will not work
```

### block_empty

```
Empty block
```

### component_name_lowercase

```
`<%name%>` will be treated as an HTML element unless it begins with a capital letter
```

### css_unused_selector

```
Unused CSS selector "%name%"
```

Svelte 会同时遍历模板和 `<style>` 标签，找出模板中未使用的 CSS 选择器，以便将其移除。

在某些情况下，选择器可能指向编译器“看不见”的元素，例如它属于 `{@html ...}` 标签，或者你正在子组件中覆盖样式。此时可使用 [`:global`](/docs/svelte/global-styles) 原样保留该选择器：

```svelte
<div class="post">{@html content}</div>

<style>
  .post :global {
    p {...}
  }
</style>
```

### custom_element_props_identifier

```
Using a rest element or a non-destructured declaration with `$props()` means that Svelte can't infer what properties to expose when creating a custom element. Consider destructuring all the props or explicitly specifying the `customElement.props` option.
```

### element_implicitly_closed

```
This element is implicitly closed by the following `%tag%`, which can cause an unexpected DOM structure. Add an explicit `%closing%` to avoid surprises.
```

在 HTML 中，某些元素会被另一个元素隐式闭合。例如，不能在 `<p>` 中嵌套另一个 `<p>`：

```html
<!-- this HTML... -->
<p><p>hello</p>

<!-- results in this DOM structure -->
<p></p>
<p>hello</p>
```

类似地，父元素的结束标签会隐式闭合所有子元素，即使那个 `</` 只是拼写错误、你本想创建一个_新_元素。为避免歧义，最好始终写出明确的结束标签。

### element_invalid_self_closing_tag

```
Self-closing HTML tags for non-void elements are ambiguous — use `<%name% ...></%name%>` rather than `<%name% ... />`
```

在 HTML 中，[并不存在自闭合标签](https://jakearchibald.com/2023/against-self-closing-tags-in-html/)。虽然下面这段代码_看起来_像一个独立元素，旁边还有一些文本……

```html
<div>
	<span class="icon" /> some text!
</div>
```

……但符合规范的 HTML 解析器（例如浏览器）实际上会把它解析成下面这样，文本位于图标_内部_：

```html
<div>
	<span class="icon"> some text! </span>
</div>
```

某些模板语言（包括 Svelte）会把 `<span />` 改写成 `<span></span>` 来“修正”HTML，另一些则严格遵循规范。两种情况都会让代码在不同上下文之间复制粘贴时产生歧义和困惑，因此 Svelte 会提示你直接写出明确的结束标签来消除歧义。

要自动完成这一改动，可以运行专门的迁移命令：

```sh
npx sv migrate self-closing-tags
```

在 Svelte 的未来版本中，自闭合标签可能会从警告升级为错误。

### event_directive_deprecated

```
Using `on:%name%` to listen to the %name% event is deprecated. Use the event attribute `on%name%` instead
```

更多信息请参阅[迁移指南](v5-migration-guide#Event-changes)。

### export_let_unused

```
Component has unused export property '%name%'. If it is for external reference only, please consider using `export const %name%`
```

### legacy_code

```
`%code%` is no longer valid — please use `%suggestion%` instead
```


### legacy_component_creation

```
Svelte 5 components are no longer classes. Instantiate them using `mount` or `hydrate` (imported from 'svelte') instead.
```

更多信息请参阅[迁移指南](v5-migration-guide#Components-are-no-longer-classes)。

### node_invalid_placement_ssr

```
%message%. When rendering this component on the server, the resulting HTML will be modified by the browser (by moving, removing, or inserting elements), likely resulting in a `hydration_mismatch` warning
```

HTML 限制了某些元素可以出现的位置。如果违反这些限制，浏览器会“修复”HTML，从而破坏 Svelte 对组件结构的假设。例如：

- `<p>hello <div>world</div></p>` 会变成 `<p>hello </p><div>world</div><p></p>`（因为 `<p>` 不能包含块级元素，`<div>` 会自动闭合 `<p>`）
- `<option><div>option a</div></option>` 会变成 `<option>option a</option>`（`<div>` 会被移除）
- `<table><tr><td>cell</td></tr></table>` 会变成 `<table><tbody><tr><td>cell</td></tr></tbody></table>`（会自动插入 `<tbody>`）

这段代码在客户端渲染组件时可以正常工作（这也是它被列为警告而非错误的原因），但如果你使用服务端渲染，就会导致水合失败。

### non_reactive_update

```
`%name%` is updated, but is not declared with `$state(...)`. Changing its value will not correctly trigger updates
```

当编译器检测到以下情况时，会抛出此警告：
- 声明变量时没有使用 `$state` 或 `$state.raw`
- 该变量被重新赋值
- 该变量在响应式上下文中被读取

在这种情况下，改变值将无法正确触发更新。示例：

```svelte
<script>
	let reactive = $state('reactive');
	let stale = 'stale';
</script>

<p>This value updates: {reactive}</p>
<p>This value does not update: {stale}</p>

<button onclick={() => {
	stale = 'updated';
	reactive = 'updated';
}}>update</button>
```

要修复此问题，请用 `$state` 包裹变量声明。

### options_deprecated_accessors

```
The `accessors` option has been deprecated. It will have no effect in runes mode
```

### options_deprecated_immutable

```
The `immutable` option has been deprecated. It will have no effect in runes mode
```

### options_missing_custom_element

```
The `customElement` option is used when generating a custom element. Did you forget the `customElement: true` compile option?
```

### options_removed_enable_sourcemap

```
The `enableSourcemap` option has been removed. Source maps are always generated now, and tooling can choose to ignore them
```

### options_removed_hydratable

```
The `hydratable` option has been removed. Svelte components are always hydratable now
```

### options_removed_loop_guard_timeout

```
The `loopGuardTimeout` option has been removed
```

### options_renamed_ssr_dom

```
`generate: "dom"` and `generate: "ssr"` options have been renamed to "client" and "server" respectively
```

### perf_avoid_inline_class

```
Avoid 'new class' — instead, declare the class at the top level scope
```

### perf_avoid_nested_class

```
Avoid declaring classes below the top level scope
```

### reactive_declaration_invalid_placement

```
Reactive declarations only exist at the top level of the instance script
```

### reactive_declaration_module_script_dependency

```
Reassignments of module-level declarations will not cause reactive statements to update
```

### script_context_deprecated

```
`context="module"` is deprecated, use the `module` attribute instead
```

```svelte
<script ---context="module"--- +++module+++>
	let foo = 'bar';
</script>
```

### script_unknown_attribute

```
Unrecognised attribute — should be one of `generics`, `lang` or `module`. If this exists for a preprocessor, ensure that the preprocessor removes it
```

### slot_element_deprecated

```
Using `<slot>` to render parent content is deprecated. Use `{@render ...}` tags instead
```

更多信息请参阅[迁移指南](v5-migration-guide#Snippets-instead-of-slots)。


### state_referenced_locally

```
This reference only captures the initial value of `%name%`. Did you mean to reference it inside a %type% instead?
```

当编译器检测到以下情况时，会抛出此警告：

- 声明了一个响应式变量
- ……随后它被重新赋值……
- ……并在同一作用域中被引用

这会“切断”与原始状态声明的关联。例如，这里的 `double` 声明只会依据 `count` 的初始值运行一次：

```svelte
<script>
	let count = $state(0);
	let double = count * 2;
</script>
```

要让它保持同步，应写成 `$derived(count * 2)`。

如果把状态传给函数，那么一旦该状态被重新赋值，函数就会失去对它的访问：

```svelte
<!--- file: Parent.svelte --->
<script>
	import { setContext } from 'svelte';

	let count = $state(0);

	// warning: state_referenced_locally
	setContext('count', count);
</script>

<button onclick={() => count++}>
	increment
</button>
```

```svelte
<!--- file: Child.svelte --->
<script>
	import { getContext } from 'svelte';

	const count = getContext('count');
</script>

<!-- This will never update -->
<p>The count is {count}</p>
```

要修复此问题，请以惰性求值的方式引用变量。对于上面的例子，可以把 `count` 包裹在一个函数中：

```svelte
<!--- file: Parent.svelte --->
<script>
	import { setContext } from 'svelte';

	let count = $state(0);
	setContext('count', +++() => count+++);
</script>

<button onclick={() => count++}>
	increment
</button>
```

```svelte
<!--- file: Child.svelte --->
<script>
	import { getContext } from 'svelte';

	const count = getContext('count');
</script>

<!-- This will update -->
<p>The count is {+++count()+++}</p>
```

更多信息请参阅[把状态传入函数]($state#Passing-state-into-functions)。

### store_rune_conflict

```
It looks like you're using the `$%name%` rune, but there is a local binding called `%name%`. Referencing a local variable with a `$` prefix will create a store subscription. Please rename `%name%` to avoid the ambiguity
```


### svelte_component_deprecated

```
`<svelte:component>` is deprecated in runes mode — components are dynamic by default
```

在 Svelte 的早期版本中，组件构造器在组件渲染时就被固定下来。换句话说，如果你希望 `X` 变化时 `<X>` 重新渲染，就必须使用 `<svelte:component this={X}>`，或者把组件放进 `{#key X}...{/key}` 块中。

在 Svelte 5 中情况不再如此——只要 `X` 变化，`<X>` 就会重新渲染。

某些情况下可以用 `<object.property>` 语法替代；在 Svelte 5 中，带属性访问的小写变量会被识别为组件。

对于复杂的组件解析逻辑，可能需要一个首字母大写的中间变量。例如，在可以使用 `@const` 的地方：

<!-- prettier-ignore -->
```svelte
{#each items as item}
	---<svelte:component this={item.condition ? Y : Z} />---
	+++{@const Component = item.condition ? Y : Z}+++
	+++<Component />+++
{/each}
```

派生值还可以用于其他上下文：

<!-- prettier-ignore -->
```svelte
<script>
	// ...
	let condition = $state(false);
	+++const Component = $derived(condition ? Y : Z);+++
</script>

---<svelte:component this={condition ? Y : Z} />---
+++<Component />+++
```

### svelte_element_invalid_this

```
`this` should be an `{expression}`. Using a string attribute value will cause an error in future versions of Svelte
```

### svelte_self_deprecated

```
`<svelte:self>` is deprecated — use self-imports (e.g. `import %name% from './%basename%'`) instead
```

更多信息请参阅[文档中的说明](legacy-svelte-self)。

### unknown_code

```
`%code%` is not a recognised code
```

```
`%code%` is not a recognised code (did you mean `%suggestion%`?)
```

## 核心要点总结

- 大多数警告属于无障碍访问（a11y）检查，可通过修正标记或 `svelte-ignore` 注释处理。
- 用 `button`、`a` 等语义元素替代非交互元素上的点击事件，并补齐键盘操作。
- HTML 标签必须合法嵌套且显式闭合，禁止自闭合标签。
- 状态需在响应式上下文中声明为 `$state`，派生值应使用 `$derived` 而非重新赋值。
- Svelte 5 中动态组件直接使用 `<X>`，无须 `<svelte:component>` 或 `{#key}` 包裹。

---

# <a id="doc-98-reference-generated-server-errors"></a> 服务端错误

<!-- 本文件由 scripts/process-messages/index.js 自动生成，请勿直接编辑；此处为对应中文译文。 -->

<!-- This file is generated by scripts/process-messages/index.js. Do not edit! -->

### async_local_storage_unavailable

```
The node API `AsyncLocalStorage` is not available, but is required to use async server rendering.
```

某些平台需要配置标志才能启用该 API，请参阅对应平台的文档。

### await_invalid

```
Encountered asynchronous work while rendering synchronously.
```

你（或你使用的框架）调用了 [`render(...)`](svelte-server#render)，但传入的组件中包含 `await` 表达式。要么对 `render` 的结果执行 `await`，要么把这个 `await`（或包含它的组件）包裹在带有 `pending` 片段的 [`<svelte:boundary>`](svelte-boundary) 中。

### dynamic_element_invalid_tag

```
`<svelte:element this="%tag%">` is not a valid element name — the element will not be rendered
```

传给 `<svelte:element>` 的 `this` 属性的值必须是合法的 HTML 元素、SVG 元素、MathML 元素或自定义元素名称。当前值含有非法字符（如空白或特殊字符），这可能带来安全风险。请确保只传入合法的标签名。

### html_deprecated

```
The `html` property of server render results has been deprecated. Use `body` instead.
```

### hydratable_clobbering

```
Attempted to set `hydratable` with key `%key%` twice with different values.

%stack%
```

当多次使用同一个键调用 `hydratable` 时会出现此错误。要避免它，你可以：
- 确保使用相同键的所有调用都得到相同的值
- 修改键，使两个实例各自唯一

```svelte
<script>
  import { hydratable } from 'svelte';

  // which one should "win" and be serialized in the rendered response?
  const one = hydratable('not-unique', () => 1);
  const two = hydratable('not-unique', () => 2);
</script>
```

### hydratable_serialization_failed

```
Failed to serialize `hydratable` data for key `%key%`.

`hydratable` can serialize anything [`uneval` from `devalue`](https://npmjs.com/package/devalue) can, plus Promises.

Cause:
%stack%
```

### invalid_csp

```
`csp.nonce` was set while `csp.hash` was `true`. These options cannot be used simultaneously.
```

### invalid_id_prefix

```
The `idPrefix` option cannot include `--`.
```

### lifecycle_function_unavailable

```
`%name%(...)` is not available on the server
```

某些方法（如 `mount`）不能在服务端上下文中调用。避免急切地调用它们，也就是说不要在渲染期间调用。

### server_context_required

```
Could not resolve `render` context.
```

某些函数（如 `hydratable`）不能在 `render(...)` 调用之外执行，例如在模块的顶层。

## 核心要点总结

- 服务端渲染含 `await` 的组件时，需要等待 `render(...)` 或使用 `svelte:boundary`。
- `<svelte:element>` 的 `this` 值必须是合法标签名。
- `hydratable` 的键必须唯一或返回相同值，且只能在渲染调用内部使用。
- `mount` 等客户端方法不能在服务端渲染期间调用。

---

# <a id="doc-98-reference-generated-server-warnings"></a> 服务端警告

<!-- 本文件由 scripts/process-messages/index.js 自动生成，请勿直接编辑；此处为对应中文译文。 -->

<!-- This file is generated by scripts/process-messages/index.js. Do not edit! -->

### unresolved_hydratable

```
A `hydratable` value with key `%key%` was created, but at least part of it was not used during the render.

The `hydratable` was initialized in:
%stack%
```

最可能的原因是：你在组件的 `script` 块中创建了 `hydratable`，随后
在带有 `pending` 片段的 `svelte:boundary` 内部对它执行了 `await`：

```svelte
<script>
  import { hydratable } from 'svelte';
	import { getUser } from '$lib/get-user.js';

	const user = hydratable('user', getUser);
</script>

<svelte:boundary>
	<h1>{(await user).name}</h1>

	{#snippet pending()}
		<div>Loading...</div>
	{/snippet}
</svelte:boundary>
```

可以考虑把 `hydratable` 调用内联到边界内部，这样它就不会在服务端被调用。

注意，当一个 `hydratable` 包含多个 Promise，而其中只有部分被实际使用时，也可能出现这种情况。

## 核心要点总结

- 在服务端渲染中应避免在边界之外 `await` `hydratable` 的结果。
- 将调用放进边界内部可避免服务端触发该警告。
- 多个 Promise 只有部分被使用时同样会触发此警告。

---

# <a id="doc-98-reference-generated-shared-errors"></a> 共享错误

<!-- 本文件由 scripts/process-messages/index.js 自动生成，请勿直接编辑；此处为对应中文译文。 -->

<!-- This file is generated by scripts/process-messages/index.js. Do not edit! -->

### custom_renderer_unavailable_on_server

```
You need to specify a custom condition to use a custom renderer in a non-browser environment such as Node. Add the `svelte-custom-renderer` resolve condition (eg. run Node with `--conditions=svelte-custom-renderer`).

If you're using a bundler, add `svelte-custom-renderer` to its list of resolve conditions instead.
```

### experimental_async_required

```
Cannot use `%name%(...)` unless the `experimental.async` compiler option is `true`
```

### invalid_default_snippet

```
Cannot use `{@render children(...)}` if the parent component uses `let:` directives. Consider using a named snippet instead
```

在如下结构中会抛出该错误：

```svelte
<!--- file: Parent.svelte --->
<List {items} let:entry>
    <span>{entry}</span>
</List>
```

```svelte
<!--- file: List.svelte --->
<script>
    let { items, children } = $props();
</script>

<ul>
    {#each items as item}
        <li>{@render children(item)}</li>
    {/each}
</ul>
```

这里，`List.svelte` 使用了 `{@render children(item)`，这意味着它期望 `Parent.svelte` 使用片段（snippet）。但 `Parent.svelte` 使用的是已弃用的 `let:` 指令。这两种 API 组合不兼容，因此抛出错误。

### invalid_snippet

```
Could not `{@render}` a non-snippet value
```

### invalid_snippet_arguments

```
A snippet function was passed invalid arguments. Snippets should only be instantiated via `{@render ...}`
```

### invalid_snippet_nullish

```
Could not `{@render}` snippet due to the expression being `null` or `undefined`. Consider using optional chaining `{@render snippet?.()}`
```

### invariant_violation

```
An invariant violation occurred, meaning Svelte's internal assumptions were flawed. This is a bug in Svelte, not your app — please open an issue at https://github.com/sveltejs/svelte, citing the following message: "%message%"
```

### lifecycle_outside_component

```
`%name%(...)` can only be used during component initialisation
```

某些生命周期方法只能在组件初始化期间使用。要修复此错误，请确保你在组件的_实例脚本顶层_调用该方法。

```svelte
<script>
    import { onMount } from 'svelte';

    function handleClick() {
        // This is wrong
        onMount(() => {})
    }

    // This is correct
    onMount(() => {})
</script>

<button onclick={handleClick}>click me</button>
```

### missing_context

```
Context was not set in the current component or any of its ancestors
```

[`createContext()`](svelte#createContext) 工具函数返回一个由 `[get, set, has]` 三个函数组成的数组。如果当前组件或其任何祖先组件都没有通过 `set` 设置上下文，那么调用 `get` 就会抛出错误。

### set_context_after_init

```
`setContext` must be called when a component first initializes, not in a subsequent effect or after an `await` expression
```

此限制仅在使用 `experimental.async` 选项时生效，该选项在 Svelte 6 中将默认启用。


### snippet_without_render_tag

```
Attempted to render a snippet without a `{@render}` block. This would cause the snippet code to be stringified instead of its content being rendered to the DOM. To fix this, change `{snippet}` to `{@render snippet()}`.
```

抛出该错误的组件大致如下所示（`children` 没有被渲染）：

```svelte
<script>
    let { children } = $props();
</script>

{children}
```

……或者如下所示（父组件传入了片段，而这里期望的是非片段值）：

```svelte
<!--- file: Parent.svelte --->
<ChildComponent>
  {#snippet label()}
    <span>Hi!</span>
  {/snippet}
</ChildComponent>
```

```svelte
<!--- file: Child.svelte --->
<script>
  let { label } = $props();
</script>

<!-- This component doesn't expect a snippet, but the parent provided one -->
<p>{label}</p>
```

### store_invalid_shape

```
`%name%` is not a store with a `subscribe` method
```

### svelte_element_invalid_this_value

```
The `this` prop on `<svelte:element>` must be a string, if defined
```

## 核心要点总结

- 片段与已弃用的 `let:` 指令不能混用。
- 生命周期方法只能在组件实例脚本的顶层调用。
- `createContext()` 的 `get` 在没有祖先设置上下文时会抛错。
- 异步相关限制只在启用 `experimental.async` 时生效。

---

# <a id="doc-98-reference-generated-shared-warnings"></a> 共享警告

<!-- 本文件由 scripts/process-messages/index.js 自动生成，请勿直接编辑；此处为对应中文译文。 -->

<!-- This file is generated by scripts/process-messages/index.js. Do not edit! -->

### dynamic_void_element_content

```
`<svelte:element this="%tag%">` is a void element — it cannot have content
```

像 `<input>` 这样的元素不能包含内容，传给它们的任何子节点都会被忽略。

### state_snapshot_uncloneable

```
Value cannot be cloned with `$state.snapshot` — the original value was returned
```

```
The following properties cannot be cloned with `$state.snapshot` — the return value contains the originals:

%properties%
```

`$state.snapshot` 会尝试克隆给定值，以返回一个不再变化的引用。某些对象无法被克隆，此时将返回原始值。在下面的示例中，`property` 会被克隆，而 `callback` 不会，因为函数不可克隆：

```js
const object = $state({ property: 'this is cloneable', callback: () => {} })
const snapshot = $state.snapshot(object);
```

## 核心要点总结

- 空元素（如 `<input>`）的子节点会被忽略。
- `$state.snapshot` 对不可克隆的对象回退为返回原值。
- 函数属于不可克隆值，因此快照中的函数引用与原对象相同。

---

# <a id="doc-98-reference-20-svelte"></a> svelte（核心模块）

> 模块：svelte

## 核心要点总结

- `svelte` 是框架的核心模块，相关 API 通过下方模块索引查阅。

---

# <a id="doc-98-reference-21-svelte-action"></a> svelte/action（动作模块）

该模块为[动作](use)提供类型定义；动作已被[附件](@attach)取代。

> 模块：svelte/action

## 核心要点总结

- `svelte/action` 仅保留用于兼容旧代码的动作类型。
- 新项目应优先使用附件（attachments）替代动作。

---

# <a id="doc-98-reference-21-svelte-animate"></a> svelte/animate（动画模块）

> 模块：svelte/animate

## 核心要点总结

- 该模块提供 `flip` 等动画函数，配合 `animate:` 指令使用。
- 具体 API 见下方的模块参考条目。

---

# <a id="doc-98-reference-21-svelte-attachments"></a> svelte/attachments（附件模块）

> 模块：svelte/attachments

## 核心要点总结

- 附件是 Svelte 5 中替代动作的元素增强机制。
- 该模块收录附件相关的类型与工具 API。

---

# <a id="doc-98-reference-21-svelte-compiler"></a> svelte/compiler（编译器模块）

> 模块：svelte/compiler

## 核心要点总结

- 该模块暴露 Svelte 编译器的编译与解析接口。
- 常用于构建工具、代码转换和静态分析。

---

# <a id="doc-98-reference-21-svelte-easing"></a> svelte/easing（缓动模块）

该模块为[过渡](transition)、[动画](animate)以及 [`svelte/motion`](svelte-motion) 模块提供缓动函数。

缓动函数接收已经过的时间进度 `t`，起点为 `0`，终点为 `1`，返回缓动后的进度。Svelte 使用该值在起始值和结束值之间进行插值。例如，`cubicIn(0.5)` 返回 `0.125`，因此从 `0` 到 `100` 的数字补间在使用该缓动函数时，会在时长过半时到达 `12.5`。

你也可以提供自己的缓动函数，例如 `(t) => t * t`。当 `t = 0` 时应返回 `0`，当 `t = 1` 时应返回 `1`。返回值是绝对进度值，而不是相对于上一次调用的增量。相同的输入必须返回相同的值：在生成 CSS 过渡关键帧时，Svelte 会在过渡开始之前反复调用该函数。

返回值并不局限于 `0` 到 `1` 之间。例如 `backIn` 会返回负值，而 `elasticOut` 可能返回大于 `1` 的值，使动画在最终稳定之前越过起始值或结束值。

> 模块：svelte/easing

## 核心要点总结

- 缓动函数把线性进度 `t`（0→1）映射为缓动后的进度。
- 内置缓动可用于过渡、动画和 `svelte/motion` 的补间。
- 自定义缓动必须保持纯函数特性：同一输入始终返回同一输出。
- 返回值可小于 0 或大于 1，用于实现回弹、弹性等动画行为。

---

# <a id="doc-98-reference-21-svelte-events"></a> svelte/events（事件模块）

> 模块：svelte/events

## 核心要点总结

- 该模块提供事件处理相关的底层工具 API。
- 详见下方的模块参考条目。

---

# <a id="doc-98-reference-21-svelte-legacy"></a> svelte/legacy（兼容模块）

该模块提供迁移期间使用的各种函数，因为某些旧特性无法与新特性一一对应地替换。所有导入都被标记为已弃用，应逐步弃用并迁移到其他方案。

> 模块：svelte/legacy

## 核心要点总结

- 该模块服务于 Svelte 4 到 Svelte 5 的迁移过渡期。
- 其中所有 API 均已弃用，不应在新代码中继续使用。

---

# <a id="doc-98-reference-21-svelte-motion"></a> svelte/motion（运动模块）

> 模块：svelte/motion

## 核心要点总结

- 该模块提供 `Tween`、`Spring` 等响应式运动原语。
- 通常与缓动函数配合使用，实现数值的平滑变化。

---

# <a id="doc-98-reference-21-svelte-reactivity-window"></a> svelte/reactivity/window（窗口响应性模块）

该模块导出各种 `window` 值的响应式版本。每一个值都有响应式的 `current` 属性，你可以在响应式上下文（模板、[派生值]($derived)和[副作用]($effect)）中直接引用它，而无需使用 [`<svelte:window>`](svelte-window) 绑定，也无需手动创建事件监听器。

```svelte
<script>
	import { innerWidth, innerHeight } from 'svelte/reactivity/window';
</script>

<p>{innerWidth.current}x{innerHeight.current}</p>
```

> 模块：svelte/reactivity/window

## 核心要点总结

- 该模块把 `window` 属性包装为带 `current` 属性的响应式对象。
- 可在模板、派生值和副作用中读取，无需手动绑定窗口事件。

---

# <a id="doc-98-reference-21-svelte-reactivity"></a> svelte/reactivity（响应性模块）

Svelte 为多种内置对象提供响应式版本，例如 [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)、[`Set`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) 和 [`URL`](https://developer.mozilla.org/en-US/docs/Web/API/URL)。它们可以像原生对象一样使用，此外该模块还提供了一些处理响应性的实用工具。

> 模块：svelte/reactivity

## 核心要点总结

- 内置对象的响应式版本用法与原生对象一致。
- 该模块还包含处理响应性的附加工具。

---

# <a id="doc-98-reference-21-svelte-renderer"></a> svelte/renderer（渲染器模块）

> 模块：svelte/renderer

## 核心要点总结

- 该模块提供自定义渲染器所需的基础接口。
- 自定义渲染场景可参见“自定义渲染器”章节。

---

# <a id="doc-98-reference-21-svelte-server"></a> svelte/server（服务端模块）

> 模块：svelte/server

## 核心要点总结

- 该模块提供服务端渲染相关 API。
- 用于在服务端生成组件标记并支持流式渲染。

---

# <a id="doc-98-reference-21-svelte-store"></a> svelte/store（存储模块）

> 模块：svelte/store

## 核心要点总结

- 该模块提供 `writable`、`readable`、`derived` 等存储 API。
- 存储是跨组件共享响应式数据的传统方式。

---

# <a id="doc-98-reference-21-svelte-transition"></a> svelte/transition（过渡模块）

该模块提供内置过渡函数，供 [`transition:`](transition) 指令使用。

> 模块：svelte/transition

## 核心要点总结

- 内置过渡函数通过 `transition:` 指令应用到元素。
- 具体函数与参数见下方的模块参考条目。

---

# <a id="doc-98-reference-30-compiler-errors"></a> 编译器错误

@include .generated/compile-errors.md

## 核心要点总结

- 本节列出 Svelte 编译阶段可能抛出的错误及其含义。
- 完整清单由编译器源码自动生成，与英文原版保持一致。

---

# <a id="doc-98-reference-30-compiler-warnings"></a> 编译器警告

如果 Svelte 在编译时发现潜在错误（例如编写了无法访问的无障碍标记），就会发出警告。

在某些具体使用场景中，警告可能并不正确。你可以在引发警告的代码行上方放置 `<!-- svelte-ignore <code> -->` 注释，以禁用这类误报。示例：

```svelte
<!-- svelte-ignore a11y_autofocus -->
<input autofocus />
```

你可以在一条注释中列出多条规则（以逗号分隔），并在旁边加上说明文字（放在括号中）：

```svelte
<!-- svelte-ignore a11y_click_events_have_key_events, a11y_no_static_element_interactions (because of reasons) -->
<div onclick>...</div>
```

@include .generated/compile-warnings.md

## 核心要点总结

- 编译器警告用于提示潜在问题，不会阻止构建。
- 误报可通过 `svelte-ignore` 注释抑制，支持一次列出多条规则。
- 注释中可用括号附加忽略原因，方便团队理解。

---

# <a id="doc-98-reference-30-runtime-errors"></a> 运行时错误

## 客户端错误

@include .generated/client-errors.md

## 服务端错误

@include .generated/server-errors.md

## 共享错误

@include .generated/shared-errors.md

## 核心要点总结

- 运行时错误按客户端、服务端和共享三类分组。
- 各错误码的详细说明见对应的生成清单。

---

# <a id="doc-98-reference-30-runtime-warnings"></a> 运行时警告

## 客户端警告

@include .generated/client-warnings.md

## 共享警告

@include .generated/shared-warnings.md

## 核心要点总结

- 运行时警告按客户端与共享两类分组。
- 各警告码的详细说明见对应的生成清单。

---

# <a id="doc-98-reference-index"></a> 参考（Reference）

本部分收录 Svelte 的 API 参考、模块说明以及编译期与运行期的错误和警告信息。

## 核心要点总结

- 参考部分包含模块 API、错误码与警告码说明。
- 错误与警告详情来自编译时自动生成的清单。

---

# <a id="doc-99-legacy-00-legacy-overview"></a> 概览（Overview）

Svelte 5 对 Svelte 的 API 引入了一些重大变更，包括[符文](what-are-runes)、[代码片段](snippet)和事件属性。因此，一些 Svelte 3/4 的特性已被弃用（除非另有说明，目前仍受支持），最终会被移除。我们建议你逐步[迁移现有代码](v5-migration-guide)。

以下页面面向：

- 仍在使用 Svelte 3/4 的人
- 使用 Svelte 5 但组件尚未迁移的人

由于 Svelte 3/4 语法在 Svelte 5 中仍然有效，我们将区分*旧版模式*和*符文模式*。一旦组件进入符文模式（可以通过使用符文，或显式设置 `runes: true` 编译器选项来选择），旧版模式特性就不再可用。

由于显式处于旧版模式的组件（因为 `<svelte:options runes={false} />`、`runes: false` 编译器选项、`export let`、`$:`、`$$props` 或 `$$restProps`），会在其引用的变量变化时重新运行模板表达式，就像 Svelte 3/4 那样。表达式通过类字段或函数调用内部读取的 `$state` 不会被追踪，因此如果 `value` 是来自 [`.svelte.js` 模块](svelte-js-files)的类实例的 `$state` 字段，`{counter.value}` 不会因 `counter.increment()` 而重新运行。要在旧版模式组件中使用这种状态，请用 [`toStore`](svelte-store#toStore) 把它转换成 store：

```svelte
<svelte:options runes={false} />

<script>
	import { toStore } from 'svelte/store';
	import { counter } from './counter.svelte.js';

	const count = toStore(() => counter.value);
</script>

<button on:click={() => counter.increment()}>{$count}</button>
```

如果你只对 Svelte 3/4 语法感兴趣，可以在 [v4.svelte.dev](https://v4.svelte.dev) 浏览其文档。

## 核心要点总结

- Svelte 5 引入符文、代码片段与事件属性，部分 3/4 特性已弃用，建议逐步迁移。
- 旧版模式与符文模式并存；进入符文模式后旧版特性不可用。
- `export let`、`$:`、`$$props` 等会让组件进入旧版模式。
- 旧版模式不追踪通过类字段或函数读取的 `$state`，可用 `toStore` 转换。
- Svelte 3/4 专门的文档在 v4.svelte.dev。

---

# <a id="doc-99-legacy-01-legacy-let"></a> 响应式 let/var 声明（Reactive let/var declarations）

在符文模式中，响应式状态用 [`$state` 符文]($state)显式声明。

在旧版模式中，组件顶层声明的变量会自动被视为*响应式*。重新赋值或修改这些变量（`count += 1` 或 `object.x = y`）会让 UI 更新。

```svelte
<script>
	let count = 0;
</script>

<button on:click={() => count += 1}>
	clicks: {count}
</button>
```

由于 Svelte 旧版模式的响应性基于*赋值*，使用 `.push()` 和 `.splice()` 等数组方法不会自动触发更新。需要随后做一次赋值来"告诉"编译器更新 UI：

```svelte
<script>
	let numbers = [1, 2, 3, 4];

	function addNumber() {
		// this method call does not trigger an update
		numbers.push(numbers.length + 1);

		// this assignment will update anything
		// that depends on `numbers`
		numbers = numbers;
	}
</script>
```

## 核心要点总结

- 符文模式用 `$state` 显式声明响应式状态；旧版模式顶层 `let` 自动响应式。
- 重新赋值或修改变量会触发 UI 更新。
- 数组方法如 `push`/`splice` 不会自动触发更新，需再赋值一次。

---

# <a id="doc-99-legacy-02-legacy-reactive-assignments"></a> 响应式 $: 语句（Reactive $: statements）

在符文模式中，对状态更新的响应由 [`$derived`]($derived) 和 [`$effect`]($effect) 符文处理。

在旧版模式中，任何顶层语句（即不在块或函数内）都可以通过加 `$:` [标签](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/label)变成响应式。这些语句在 `<script>` 中其他代码之后、组件标记渲染之前运行，之后在其依赖的值变化时运行。

```svelte
<script>
	let a = 1;
	let b = 2;

	// this is a 'reactive statement', and it will re-run
	// when `a`, `b` or `sum` change
	$: console.log(`${a} + ${b} = ${sum}`);

	// this is a 'reactive assignment' — `sum` will be
	// recalculated when `a` or `b` change. It is
	// not necessary to declare `sum` separately
	$: sum = a + b;
</script>
```

语句按其依赖和赋值进行*拓扑*排序：由于 `console.log` 语句依赖 `sum`，即使 `sum` 在源码中出现得更晚，也会先计算它。

多条语句可以放在一个块中组合：

```js
// @noErrors
$: {
	// recalculate `total` when `items` changes
	total = 0;

	for (const item of items) {
		total += item.value;
	}
}
```

响应式赋值的左侧可以是标识符，也可以是解构赋值：

```js
// @noErrors
$: ({ larry, moe, curly } = stooges);
```

## 理解依赖

`$:` 语句的依赖在编译时确定——即语句中引用（但未赋值）的变量。

换句话说，下面这样的语句在 `count` 变化时*不会*重新运行，因为编译器"看不到"这个依赖：

```js
// @noErrors
let count = 0;
let double = () => count * 2;

$: doubled = double();
```

类似地，如果依赖被间接引用，拓扑排序也会失效：`z` 永远不会更新，因为更新时 `y` 不被视为"脏"。把 `$: z = y` 移到 `$: setY(x)` 下面即可修复：

```svelte
<script>
	let x = 0;
	let y = 0;

	$: z = y;
	$: setY(x);

	function setY(value) {
		y = value;
	}
</script>
```

## 仅限浏览器的代码

响应式语句在服务端渲染和浏览器中都会运行。这意味着任何只应在浏览器中运行的代码必须包裹在 `if` 块中：

```js
// @noErrors
$: if (browser) {
	document.title = title;
}
```

## 核心要点总结

- 符文模式用 `$derived`/`$effect`；旧版模式用 `$:` 标签创建响应式语句与赋值。
- 语句在脚本代码后、标记渲染前运行，并在依赖变化时重跑。
- 语句按依赖拓扑排序；可组合成块，左侧支持解构。
- 依赖在编译时静态确定，间接引用会导致依赖失效或排序错误。
- 仅限浏览器的代码需包裹在 `if` 块中，因为 SSR 也会执行响应式语句。

---

# <a id="doc-99-legacy-03-legacy-export-let"></a> export let（属性声明）

在符文模式中，[组件属性](basic-markup#Component-props)用 [`$props`]($props) 符文声明，让父组件传入数据。

在旧版模式中，属性用 `export` 关键字标记，并且可以有默认值：

```svelte
<script>
	export let foo;
	export let bar = 'default value';

	// Values that are passed in as props
	// are immediately available
	console.log({ foo });
</script>
```

如果组件创建时值原本会是 `undefined`，就使用默认值。

> [!NOTE] 与符文模式不同，如果父组件把属性从已定义的值改成 `undefined`，它*不会*回退到初始值。

没有默认值的属性被视为*必需的*，如果没有提供值，Svelte 会在开发时打印警告；可以通过把默认值指定为 `undefined` 来消除该警告：

```js
export let foo +++= undefined;+++
```

## 组件导出

导出的 `const`、`class` 或 `function` 声明*不会*被视为属性——它们会成为组件 API 的一部分：

```svelte
<!--- file: Greeter.svelte--->
<script>
	export function greet(name) {
		alert(`hello ${name}!`);
	}
</script>
```

```svelte
<!--- file: App.svelte --->
<script>
	import Greeter from './Greeter.svelte';

	let greeter;
</script>

<Greeter bind:this={greeter} />

<button on:click={() => greeter.greet('world')}>
	greet
</button>
```

## 重命名属性

`export` 关键字可以与声明分开出现。这对重命名属性很有用，例如遇到保留字时：

```svelte
<!--- file: App.svelte --->
<script>
	/** @type {string} */
	let className;

	// creates a `class` property, even
	// though it is a reserved word
	export { className as class };
</script>
```

## 核心要点总结

- 符文模式用 `$props`；旧版模式用 `export let` 声明属性，可带默认值。
- 父组件把属性改为 `undefined` 不会回退到默认值（与符文模式不同）。
- 无默认值的属性是必需的，开发时会警告，可用 `= undefined` 抑制。
- 导出的 `const`/`class`/`function` 不是属性，而是组件 API，可通过 `bind:this` 访问。
- `export { x as class }` 可把属性重命名为保留字。

---

# <a id="doc-99-legacy-04-legacy-props-and-restprops"></a> $$props 与 $$restProps

在符文模式中，用 [`$props`]($props) 符文很容易得到一个包含所有传入属性的对象。

在旧版模式中，我们使用 `$$props` 和 `$$restProps`：

- `$$props` 包含所有传入的属性，包括那些没有用 `export` 关键字单独声明的属性
- `$$restProps` 包含所有传入的属性，*但不包括*那些单独声明的属性

例如，一个 `<Button>` 组件可能需要把除 `variant` 属性外的所有属性转发给它自己的 `<button>` 元素：

```svelte
<script>
	export let variant;
</script>

<button {...$$restProps} class="variant-{variant} {$$props.class ?? ''}">
	click me
</button>

<style>
	.variant-danger {
		background: red;
	}
</style>
```

在 Svelte 3/4 中，使用 `$$props` 和 `$$restProps` 会带来轻微的性能损失，因此只在需要时使用。

## 核心要点总结

- 符文模式用 `$props()` 获取全部属性；旧版模式用 `$$props` 与 `$$restProps`。
- `$$props` 含所有属性，`$$restProps` 排除已单独声明的属性。
- 常用于把剩余属性透传到元素上。
- 在 Svelte 3/4 中有轻微性能开销，应按需使用。

---

# <a id="doc-99-legacy-10-legacy-on"></a> on:（事件指令）

在符文模式中，事件处理器和其他任何属性或属性一样。

在旧版模式中，我们使用 `on:` 指令：

```svelte
<!--- file: App.svelte --->
<script>
	let count = 0;

	/** @param {MouseEvent} event */
	function handleClick(event) {
		count += 1;
	}
</script>

<button on:click={handleClick}>
	count: {count}
</button>
```

处理器可以内联声明，没有性能损失：

```svelte
<button on:click={() => (count += 1)}>
	count: {count}
</button>
```

|  |  |
| --- | --- |
用 `|` 字符为元素事件处理器添加*修饰符*。

```svelte
<form on:submit|preventDefault={handleSubmit}>
	<!-- the `submit` event's default is prevented,
	     so the page won't reload -->
</form>
```

可用的修饰符有：

- `preventDefault` —— 在运行处理器前调用 `event.preventDefault()`
- `stopPropagation` —— 调用 `event.stopPropagation()`，阻止事件到达下一个元素
- `stopImmediatePropagation` —— 调用 `event.stopImmediatePropagation()`，阻止同一事件的其他监听器被触发
- `passive` —— 提升触摸/滚轮事件的滚动性能（Svelte 会在安全处自动添加）
- `nonpassive` —— 显式设置 `passive: false`
- `capture` —— 在*捕获*阶段而非*冒泡*阶段触发处理器
- `once` —— 处理器首次运行后移除
- `self` —— 仅当 `event.target` 是元素本身时触发处理器
- `trusted` —— 仅当 `event.isTrusted` 为 `true` 时触发，即事件由用户操作触发

|  |  |  |
| --- | --- | --- |
修饰符可以链式组合，如 `on:click|once|capture={...}`。

如果 `on:` 指令不带值使用，组件会*转发*事件，即组件的使用者可以监听它。

```svelte
<button on:click>
	The component itself will emit the click event
</button>
```

同一事件可以有多个监听器：

```svelte
<!--- file: App.svelte --->
<script>
	let count = 0;

	function increment() {
		count += 1;
	}

	/** @param {MouseEvent} event */
	function log(event) {
		console.log(event);
	}
</script>

<button on:click={increment} on:click={log}>
	clicks: {count}
</button>
```


## 组件事件

组件可以在初始化时创建一个*派发器*来派发事件：

```svelte
<!--- file: Stepper.svelte -->
<script>
	import { createEventDispatcher } from 'svelte';
	const dispatch = createEventDispatcher();
</script>

<button on:click={() => dispatch('decrement')}>decrement</button>
<button on:click={() => dispatch('increment')}>increment</button>
```

`dispatch` 创建一个 [`CustomEvent`](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent)。如果提供第二个参数，它会成为事件对象的 `detail` 属性。

该组件的使用者可以监听派发的事件：

```svelte
<script>
	import Stepper from './Stepper.svelte';

	let n = 0;
</script>

<Stepper
	on:decrement={() => n -= 1}
	on:increment={() => n += 1}
/>

<p>n: {n}</p>
```

组件事件不冒泡——父组件只能监听其直接子组件上的事件。

除 `once` 外，修饰符对组件事件处理器无效。

> [!NOTE]
> 如果计划最终迁移到 Svelte 5，请改用回调属性。这会让升级更容易，因为 `createEventDispatcher` 已被弃用：
>
> ```svelte
> <!--- file: Stepper.svelte --->
> <script>
> 	export let decrement;
> 	export let increment;
> </script>
>
> <button on:click={decrement}>decrement</button>
> <button on:click={increment}>increment</button>
> ```

## 核心要点总结

- 符文模式事件处理器是普通属性；旧版模式用 `on:` 指令，支持内联处理器。
- 修饰符包括 preventDefault、stopPropagation、capture、once、self 等，可链式组合。
- 无值的 `on:click` 会转发事件；同一事件可有多个监听器。
- 组件用 `createEventDispatcher` 派发 CustomEvent，事件不冒泡，修饰符受限。
- 计划迁移到 Svelte 5 应使用回调属性而非已弃用的 `createEventDispatcher`。

---

# <a id="doc-99-legacy-20-legacy-slots"></a> <slot>（插槽）

在 Svelte 5 中，内容可以以[代码片段](snippet)的形式传给组件，并用[渲染标签](@render)渲染。

在旧版模式中，组件标签内的内容被视为*插槽内容*，组件可以用 `<slot>` 元素渲染它：

```svelte
<!--- file: App.svelte --->
<script>
	import Modal from './Modal.svelte';
</script>

<Modal>This is some slotted content</Modal>
```

```svelte
<!--- file: Modal.svelte --->
<div class="modal">
	<slot></slot>
</div>
```

> [!NOTE] 如果要渲染普通的 `<slot>` 元素，可以用 `<svelte:element this={'slot'} />`。

## 具名插槽

除了默认插槽，组件还可以有*具名*插槽。在父组件一侧，给直接位于组件标签内的元素、组件或 [`<svelte:fragment>`](legacy-svelte-fragment) 添加 `slot="..."` 属性。

```svelte
<!--- file: App.svelte --->
<script>
	import Modal from './Modal.svelte';

	let open = true;
</script>

{#if open}
	<Modal>
		This is some slotted content

		+++<div slot="buttons">+++
			<button on:click={() => open = false}>
				close
			</button>
		+++</div>+++
	</Modal>
{/if}
```

在子组件一侧，添加对应的 `<slot name="...">` 元素：

```svelte
<!--- file: Modal.svelte --->
<div class="modal">
	<slot></slot>
	<hr>
	+++<slot name="buttons"></slot>+++
</div>
```

## 回退内容

如果没有提供插槽内容，组件可以把回退内容放在 `<slot>` 元素内部来定义：

```svelte
<slot>
	This will be rendered if no slotted content is provided
</slot>
```


## 向插槽内容传递数据

插槽可以渲染零次或多次，并可以通过属性把值*回传*给父组件。父组件用 `let:` 指令把值暴露给插槽模板。

```svelte
<!--- file: FancyList.svelte --->
<ul>
	{#each items as data}
		<li class="fancy">
			<!-- 'item' here... -->
			<slot item={process(data)} />
		</li>
	{/each}
</ul>
```

```svelte
<!--- file: App.svelte --->
<!-- ...corresponds to 'item' here: -->
<FancyList {items} let:item={processed}>
	<div>{processed.text}</div>
</FancyList>
```

通常的简写规则适用——`let:item` 等价于 `let:item={item}`，`<slot {item}>` 等价于 `<slot item={item}>`。

具名插槽也可以暴露值。`let:` 指令放在带 `slot` 属性的元素上。

```svelte
<!--- file: FancyList.svelte --->
<ul>
	{#each items as item}
		<li class="fancy">
			<slot name="item" item={process(data)} />
		</li>
	{/each}
</ul>

<slot name="footer" />
```

```svelte
<!--- file: App.svelte --->
<FancyList {items}>
	<div slot="item" let:item>{item.text}</div>
	<p slot="footer">Copyright (c) 2019 Svelte Industries</p>
</FancyList>
```

## 核心要点总结

- Svelte 5 用代码片段与渲染标签；旧版模式用 `<slot>` 渲染组件标签内的内容。
- 具名插槽用 `slot="..."` 和 `<slot name="...">` 配对。
- `<slot>` 内的内容作为未提供插槽时的回退内容。
- 插槽通过属性回传值，父组件用 `let:` 接收，支持简写。
- 具名插槽的 `let:` 放在带 `slot` 属性的元素上。

---

# <a id="doc-99-legacy-21-legacy-slots"></a> $$slots（插槽检测）

在符文模式中，我们知道哪些[代码片段](snippet)被提供给组件，因为它们就是普通属性。

在旧版模式中，判断某个插槽是否提供了内容的方法是 `$$slots` 对象，它的键是父组件传给组件的插槽名称。

```svelte
<!--- file: Card.svelte --->
<div>
	<slot name="title" />
	{#if $$slots.description}
		<!-- This <hr> and slot will render only if `slot="description"` is provided. -->
		<hr />
		<slot name="description" />
	{/if}
</div>
```

```svelte
<!--- file: App.svelte --->
<Card>
	<h1 slot="title">Blog Post Title</h1>
	<!-- No slot named "description" was provided so the optional slot will not be rendered. -->
</Card>
```

## 核心要点总结

- 符文模式通过普通属性即可知道传入了哪些代码片段。
- 旧版模式用 `$$slots` 对象判断插槽是否提供了内容，键为插槽名。
- 常用于条件渲染可选插槽及其周边元素。

---

# <a id="doc-99-legacy-22-legacy-svelte-fragment"></a> <svelte:fragment>（片段容器）

`<svelte:fragment>` 元素让你可以把内容放入[具名插槽](legacy-slots)，而无需用容器 DOM 元素包裹它。这能保持文档的流式布局不被破坏。

```svelte
<!--- file: Widget.svelte --->
<div>
	<slot name="header">No header was provided</slot>
	<p>Some content between header and footer</p>
	<slot name="footer" />
</div>
```

```svelte
<!--- file: App.svelte --->
<script>
	import Widget from './Widget.svelte';
</script>

<Widget>
	<h1 slot="header">Hello</h1>
	<svelte:fragment slot="footer">
		<p>All rights reserved.</p>
		<p>Copyright (c) 2019 Svelte Industries</p>
	</svelte:fragment>
</Widget>
```

> [!NOTE]
> 在 Svelte 5+ 中这个概念已经过时，因为代码片段不会创建包裹元素

## 核心要点总结

- `<svelte:fragment>` 在不引入容器 DOM 元素的前提下把内容放入具名插槽。
- 保持文档流式布局，常用于页头/页脚等多节点插槽。
- Svelte 5+ 中代码片段不创建包裹元素，此概念已过时。

---

# <a id="doc-99-legacy-30-legacy-svelte-component"></a> <svelte:component>（动态组件）

在符文模式中，如果 `MyComponent` 的值变化，`<MyComponent>` 会重新渲染。示例见 [Svelte 5 迁移指南](/docs/svelte/v5-migration-guide#svelte:component-is-no-longer-necessary)。

在旧版模式中则不会——必须使用 `<svelte:component>`，它会在 `this` 表达式的值变化时销毁并重新创建组件实例：

```svelte
<svelte:component this={MyComponent} />
```

如果 `this` 为假值，则不渲染任何组件。

## 核心要点总结

- 符文模式下 `<MyComponent>` 随变量值变化自动重渲染，不再需要 `<svelte:component>`。
- 旧版模式用 `<svelte:component this={...}>`，`this` 变化时销毁并重建组件实例。
- `this` 为假值时不渲染组件。

---

# <a id="doc-99-legacy-31-legacy-svelte-self"></a> <svelte:self>（自引用组件）

`<svelte:self>` 元素让组件可以递归地包含自身。

它不能出现在标记顶层；必须位于 if 或 each 块内，或被传给组件的插槽，以防止无限循环。

```svelte
<script>
	export let count;
</script>

{#if count > 0}
	<p>counting down... {count}</p>
	<svelte:self count={count - 1} />
{:else}
	<p>lift-off!</p>
{/if}
```

> [!NOTE]
> 这个概念已经过时，因为组件可以导入自身：
> ```svelte
> <!--- file: App.svelte --->
> <script>
> 	import Self from './App.svelte'
> 	export let count;
> </script>
>
> {#if count > 0}
> 	<p>counting down... {count}</p>
> 	<Self count={count - 1} />
> {:else}
> 	<p>lift-off!</p>
> {/if}
> ```

## 核心要点总结

- `<svelte:self>` 允许组件递归包含自身，旧版模式特性。
- 必须放在 if/each 块或插槽内，避免无限循环。
- 现代做法是直接导入组件自身，此概念已过时。

---

# <a id="doc-99-legacy-40-legacy-component-api"></a> 命令式组件 API（Imperative component API）

在 Svelte 3 和 4 中，与组件交互的 API 与 Svelte 5 不同。注意，本页*不*适用于 Svelte 5 应用中的旧版模式组件。


## 创建组件

```ts
// @noErrors
const component = new Component(options);
```

客户端组件——即以 `generate: 'dom'` 编译（或未指定 `generate` 选项）的组件——是一个 JavaScript 类。

```ts
// @noErrors
import App from './App.svelte';

const app = new App({
	target: document.body,
	props: {
		// assuming App.svelte contains something like
		// `export let answer`:
		answer: 42
	}
});
```

可以提供以下初始化选项：

| 选项      | 默认值      | 描述                                                                                             |
| --------- | ----------- | ------------------------------------------------------------------------------------------------ |
| `target`  | **无**      | 要渲染到的 `HTMLElement` 或 `ShadowRoot`。此选项必填                                              |
| `anchor`  | `null`      | `target` 的一个子节点，组件将紧挨着它之前渲染                                                     |
| `props`   | `{}`        | 提供给组件的属性对象                                                                             |
| `context` | `new Map()` | 提供给组件的根级上下文键值对的 `Map`                                                              |
| `hydrate` | `false`     | 见下文                                                                                           |
| `intro`   | `false`     | 若为 `true`，在初次渲染时播放过渡，而不是等待后续状态变化                                          |

`target` 中已有的子节点会被保留在原处。

`hydrate` 选项让 Svelte 升级已有 DOM（通常来自服务端渲染），而不是创建新元素。只有当组件以 [`hydratable: true` 选项](/docs/svelte-compiler#compile)编译时才有效。`<head>` 元素的水合只有在服务端渲染代码也以 `hydratable: true` 编译时才能正常工作，该选项会给 `<head>` 中每个元素添加标记，让组件知道水合时该移除哪些元素。

虽然 `target` 的子节点通常保持不变，但 `hydrate: true` 会导致所有子节点被移除。因此 `anchor` 选项不能与 `hydrate: true` 同时使用。

已有 DOM 不需要与组件完全匹配——Svelte 会在运行过程中"修复"DOM。

```ts
/// file: index.js
// @noErrors
import App from './App.svelte';

const app = new App({
	target: document.querySelector('#server-rendered-html'),
	hydrate: true
});
```

> [!NOTE]
> 在 Svelte 5+ 中，改用 [`mount`](svelte#mount)

## `$set`

```ts
// @noErrors
component.$set(props);
```

以编程方式在实例上设置属性。`component.$set({ x: 1 })` 等价于组件 `<script>` 块中的 `x = 1`。

调用此方法会调度下一次微任务更新——DOM *不会*同步更新。

```ts
// @noErrors
component.$set({ answer: 42 });
```

> [!NOTE]
> 在 Svelte 5+ 中，改用 `$state` 创建组件属性并更新它
>
> ```js
> // @noErrors
> let props = $state({ answer: 42 });
> const component = mount(Component, { props });
> // ...
> props.answer = 24;
> ```

## `$on`

```ts
// @noErrors
component.$on(ev, callback);
```

使 `callback` 函数在组件派发 `event` 时被调用。

返回一个函数，调用它会移除事件监听器。

```ts
// @noErrors
const off = component.$on('selected', (event) => {
	console.log(event.detail.selection);
});

off();
```

> [!NOTE]
> 在 Svelte 5+ 中，改用回调属性

## `$destroy`

```js
// @noErrors
component.$destroy();
```

从 DOM 中移除组件并触发所有 `onDestroy` 处理器。

> [!NOTE]
> 在 Svelte 5+ 中，改用 [`unmount`](svelte#unmount)

## 组件属性

```js
// @noErrors
component.prop;
```

```js
// @noErrors
component.prop = value;
```

如果组件以 `accessors: true` 编译，每个实例都会有对应组件各属性的 getter 和 setter。设置值会导致*同步*更新，而不是 `component.$set(...)` 默认的异步更新。

默认情况下 `accessors` 为 `false`，除非编译为自定义元素。

```js
// @noErrors
console.log(component.count);
component.count += 1;
```

> [!NOTE]
> 在 Svelte 5+ 中这个概念已过时。如果想让属性从外部可访问，请 `export` 它们


## 服务端组件 API

```js
// @noErrors
const result = Component.render(...)
```

与客户端组件不同，服务端组件在渲染后没有生命周期——它们的全部工作就是创建一些 HTML 和 CSS。因此 API 有些不同。

服务端组件暴露一个 `render` 方法，可用可选属性调用。它返回一个带 `head`、`html` 和 `css` 属性的对象，其中 `head` 包含遇到的所有 `<svelte:head>` 元素的内容。

可以用 `svelte/register` 把 Svelte 组件直接导入 Node。

```js
// @noErrors
require('svelte/register');

const App = require('./App.svelte').default;

const { head, html, css } = App.render({
	answer: 42
});
```

`.render()` 方法接受以下参数：

| 参数      | 默认值 | 描述                         |
| --------- | ------ | ---------------------------- |
| `props`   | `{}`   | 提供给组件的属性对象         |
| `options` | `{}`   | 选项对象                     |

`options` 对象接受以下选项：

| 选项      | 默认值      | 描述                                                   |
| --------- | ----------- | ------------------------------------------------------ |
| `context` | `new Map()` | 提供给组件的根级上下文键值对的 `Map`                   |

```js
// @noErrors
const { head, html, css } = App.render(
	// props
	{ answer: 42 },
	// options
	{
		context: new Map([['context-key', 'context-value']])
	}
);
```

> [!NOTE]
> 在 Svelte 5+ 中，改用 [`render`](svelte-server#render)

## 核心要点总结

- Svelte 3/4 用 `new Component(options)` 创建组件，支持 target、anchor、props、context、hydrate、intro 选项。
- `hydrate` 升级已有 DOM，需 `hydratable: true`，且与 `anchor` 互斥。
- `$set` 异步更新属性，`$on` 监听事件并返回注销函数，`$destroy` 移除组件。
- `accessors: true` 让属性访问触发同步更新，默认 `false`。
- 服务端组件用 `render(props, options)` 返回 head/html/css，Svelte 5+ 改用新 API。

---

# <a id="doc-99-legacy-index"></a> 旧版 API（Legacy APIs）

本部分记录 Svelte 3/4 的特性与 API，这些在 Svelte 5 中已弃用或过时，供仍在使用旧版模式的开发者参考。

## 核心要点总结

- 响应式 `let` 声明与 `$:` 语句是旧版模式的核心响应性机制。
- `export let` 声明属性，`$$props` / `$$restProps` 访问全部属性。
- `on:` 指令与修饰符处理事件；`createEventDispatcher` 派发组件事件。
- `<slot>`、`$$slots`、`<svelte:fragment>` 实现插槽内容分发。
- `<svelte:component>`、`<svelte:self>` 处理动态与递归组件。
- 旧版命令式 API（`new Component`、`$set`、`$on`、`$destroy`）在 Svelte 5 中已被替代。

---
