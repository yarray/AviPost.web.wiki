## HTML

应尽量表达 semantic，有三种方式：

1. tag: 如 ```<h1>```，html5 引入的 ```<article>``` 等
2. attributes: 如 ```rel```，html5 引入的 ```data-*``` 等
3. class: 最灵活但语义也最弱的方式

p.s. 常用的 class 里其实包含 semantic 和 presentational 两种，如 ``` class="button" ``` 是 semantic 的，``` class="col-2" ``` 是 presentational 的，也有加入 functional 成为三种的说法，但我目前还不太明白区别。

由1至3选择。

> 问题：ARIA，RDFa，microdata，microformats 是什么关系？兼容性如何？要不要用？

--------------------------------

a) accessibility的事情以后再考虑吧，对大的架构不会有很大影响  

b) functional应该是指state一类的class吧，例如is-open, is-collapsed一类的？



## CSS

根据是否紧密联系 html 的 semantic 有如下选择，几个选择都有自己的优点和问题：

1. css + semantic selectors

  ``` html
  <button class="preview active"></button>
  ```

  ``` css
  button.preview.active {
      border-radius: 5px;
      color: red;
  }
  ```

  缺点：
  * 没法进行高层的 style 抽象，比如 "red round" 或者 "big"，会导致冗余
  * 不兼容许多现有的 css 库
  * semantic 命名困难且有时并无必要，严格的 semantic 命名体系要求网页样式逻辑的高度一致性，但事实上很多时候更重要的是视觉上合理

2. css + atomic helper rules

  ``` html
  <button class="round-corner red"></button>
  ```

  ``` css
  .round-corner
  {
      border-radius: 5px;
  }
  .red {
      color: red;
  }
  ```

  p.s. .round-corner 和 .red 保持名符其实，内容几乎不改（如 round-corner 只改半径，red 只改用何种红色等），所以叫 atomic，
  p.s.2 雅虎在一些项目中使用此方法

  缺点：
  * 等于在 element 上写 style + 自定义的高层样式抽象，违反 SoC，但有人 argue 这里 SoC 不好
  * class bloating，造成 html 可读性下降
  * 主题更改几乎不可能，media query 变得奇怪，比如 .round-corner 需要在某些情况下不生效

3. css + semantic selectors + declare once

  在 1 的基础上，把重复的 declaration 放到一起，如把 1 中常规写法

  ``` css
  button.preview.active {
      border-radius: 5px;
      color: white;
  }
  button.edit.active {
      border-radius: 5px;
      color: blue;
  }
  ```

  改为

  ``` css
  button.preview.active,
  button.edit.active {
      border-radius: 5px;
  }
  button.preview.active {
      color: white;
  }
  button.edit.active {
      color: blue;
  }
  ```

  缺点：
  * 解决了 1 中无高层抽象带来的冗余问题，但是其它缺点都存在
  * 倾向于按 declaration 而不是 selector 组织，难以查找

4. semantic + preprocessor with mixin

  以 LESS 为例：

  ``` css
  .round-corner {
      border-radius: 5px;
  }
  button.preview.active {
      .round-corner;
      color: white;
  }
  button.edit.active {
      .round-corner;
      color: blue;
  }
  ```

  缺点：
  * 增加依赖，导致 lockin 等一系列问题
  * 生成的代码冗余，导致尺寸变大
  * 一些额外的特性可能导致代码复杂度增加（如 sass 中的 @extend，逻辑语句等）

5. semantic + cssnext variables

  ``` css
  :root {
      --roundRadius: 5px;
  }

  button.preview.active {
      border-radius: var(--roundRadius);
      color: white;
  }
  button.edit.active {
      border-radius: var(--roundRadius);
      color: blue;
  }
  ```

  此方法可视为轻量级的 4，具有 future proof 的优点。

  缺点：
  * 继承 1 的所有缺点，只是稍缓解了冗余
  * 这里的 variable 只能定义全局的，一定程度上更削弱了有用性
  * 可见的 css 标准计划里没有 mixin，短期内达到 4 的水平可能性不大

  变种：postcss + cssnext + mixin plugin
  此路线比 4 轻量，lockin 也因而轻一些，附加缺点是 mixin 的 plugin 健壮性未知

-----------------------------------
没太看懂你的前三个选项，round-corner和red这种class定义在button元素上没有什么意义吧? 如果大多数button都是圆角就直接定义在button元素上，个别的直接通过wrapper的class或者id来overwrite就可以吧？颜色的话可以通过button的category来指定，比如`.confirm-btn`，`.discard-btn`

a) preprocessor估计现阶段还是要用的

b) css的structure可以参考那个 [SMACSS](https://smacss.com/)

## ES6

尽可能使用 ES6 特性是确定无疑的，但由于浏览器支持问题，仍需要做出权衡：

1. 支持所有主流浏览器的近期版本（Chrome/Firefox/IE/Safari）
2. 仅支持近期的 Chrome 和 Firefox：因为其它浏览器对标准支持一般远逊于此二者（尤其是IE），这样可以多许多特性可用
3. 1 或 2 + polyfill

  优点：
  
  * 侵入性小，易于替换成其它实现
  * 粒度细，可按需添加
  * 与其它工具配合容易（如测试框架），因为是合法的 js 代码
  
  缺点：
  
  * 一些特性无法这样解决，如 arrow function 等
  * polyfill 可能与标准有出入

4. transpiler

  优点：
  
  * 可以使用大部分 es6 特性，包括新的语法
  * 可以支持更大范围的浏览器
  * targeted browsers 更清晰
  
  缺点
  
  * 在不支持的环境下会成为语法错误的代码
  * 生成的代码不可读（可用 sourcemap 部分解决）
  * 与其它工具协作时需使用编译后的代码
  
  最后一个缺点的例子：
  
  使用 commonjs + browerify，即使添加了 polyfill，在用 mocha 测试时原始代码也不需要过 browserify，而可以当成 nodejs 代码测试。如有 transpiler 这一道工序则 transpiler 不可省去，甚至需要动用 browserify + 插件（假设使用了 es6 module 之类的语法）。此外由于测的是生成代码，调试和报错信息等前景都不明，至少大大增加了复杂度。


--------------------------------------------------------

放心用es6吧，只支持最新的chrome和firefox就行，原因1:暂时人力不够；原因2:没有必要为落后买单，尤其我们还处在prototype阶段。


## UI

以下方案包含若干可能添加的依赖，有些可以用也可以参考风格写自己的代码。

1. MVC 框架
  
  包括 Angular，Ember，Backbone 等，主特性是数据绑定和 M-V-C 间的事件通知机制，多利用增强的 html（使用另一种模板语言或使用自定义 attributes），内容非常丰富，一般提供自己的 DI 框架。**此选项与本项目原则冲突不采用**。整体而言这类巨型 MVC 框架的缺点有：
  
  * 太自成体系，难以和其它工具兼容
  * 易抽象泄漏，且泄漏后问题巨大
  * 非标准且抽象过于 practical，学习成本高而长期收益可疑
  
2. V 层库或 MVVM / MVP
  
  此类会大幅改变 V 层的抽象，主要代表是 React.js，略小众但仍活跃的有 Riot.js，一般逻辑是：
  
  ```
  changed data -> virtual dom -> diff -> real dom modifications
  ```
  
  与常见 MVC 框架相反，其将 markup 的结构写进 js，一般提供类似 html 的语言，react 是 jsx，riot 是 riot-tag。
  
  优点：
  
  * 利于实现 ui 模块，可重用性高
  * lock-in 效应不强，因其调用一般只是类同 custom elements，不干扰其它部分的代码。
  * React-native 可能使得 iOS app 的编写更加简单。
  * 有报告称因使用 virtual dom 性能可能比许多自写 dom 操作的代码更快，但也有人表示质疑。
  
  缺点：
  
  * 如使用 jsx 等，其与 html 的相似而细微不同可能导致混乱，且非标准语言的工具链不可靠。
  * 如使用 virtual dom api，则结构较不直观，不利于书写 css。
  * React-native 有一个非常可疑的协议，宣称一旦 facebook 认为使用者侵犯其专利，则可随时中断使用权。
  
3. 控件库
  
  此类 API 风格多样，其中比较典型的是 Masonry，用一个 HTMLElement 去初始化控件，然后在数据改变时手动更新界面：
    
  ``` html
  <ul id="gallery">
      <li></li>
      <li></li>
  </ul> 
  ```
  
  ``` javascript
  var gallery = document.getElementById('gallery');
  
  var masonry = new Masonry(gallery, {
      itemSelector: 'li',
      gutter: 0
  });
  
  ```
  
  在元素改变时需要自己通知 UI，如
  
  ``` javascript
  masonry.appended(element);
  ```
  
  也可能包含动作，如重新布局：
  
  ``` javascript
  masonry.layout();
  ```
  
  注意此 API 不与 model 交互，另一些 API 则包含接收 model 和事件绑定的部分。
  
  优点：
  
  * 几乎不影响其它部分的代码
  * 原生 html
  * 接口灵活甚至可自己扩展
  
  缺点：
  
  * html 的结构与界面逻辑隐性耦合，需要提供特定的结构的 markup，或给定特定的 class
  * 需要自己更新
  * 遇到需要扩展但接口未开放仍然是个问题
  * 不是所有的界面逻辑都可以抽象为控件，对整体界面元素的控制也较困难
  * 需要自己提供 model 的抽象
  
4. css(+js) 框架
  
  此类主要提供控件的样式，但也提供一些行为简单的控件。代表是 bootstrap，foundation，semantic ui 等。
  
  优点：
  
  * 对整体干扰极小
  * 原生 html，甚至不需要写 js 代码
  
  缺点：
  
  * 具有 3 的所有缺点
  * 未必有可编程接口，更改行为困难
  * 只有非常简单的控件
  * 自动加载，过程无法干预


## 控制流
  
1. Event / Callback
  
  JavaScript 默认控制流。

  优点：

  * 原生
  * 体现语言的本质

  缺点：

  * 控制流不清
  * 嵌套极繁琐
  * 错误处理不便

2. Promise
  
  ES6 标准，主流浏览器已支持。备选库：Q

  优点：

  * 原生
  * 控制流清晰
  * 错误处理方便
  * 擅长异步表达

  缺点：
  
  * 大部分 API 都并不是 promise 风格的，需要封装
  * 用则全用，与回调混用一定程度上会造成抽象的冲突
  * resolve 是一次性的，难用于事件

3. Stream (functional reactive programming or FRP)
  
  从 fp 社区特别是 Haskell 社区出来的抽象，特点是直接对时间序列建模。严格来说 Stream 对应 reactive programming，但 functional reactive programming 最能体现其精髓。
  
  Stream: T -> a 是时间到任意类型的映射，在此域中进行各种无副作用的变换，如（conceptual code）：
  
  1. 用户点击 -> 发出 beep 声音
    
      ``` python
      clickStream = [click, click, click, click, ...
      f = (click) -> beep
      beepStream = map(clickStream, f) # = [beep, beep, beep, ...
      ```
    
  2. 用户点击 -> 计数器+1
   
      ``` python
      clickStream = [click, click, click, click, ...
      f = (click) -> 1
      beepStream = scan(clickStream, f, 0) # = [1, 2, 3, ...
      ```
    
  3. 用户双击 -> 发出 beep 声音
  
      ``` python
      clickStream = [click, click, click, click, ...
      f = (click, click) -> beep
      beepStream = map(
          group(clickStream, 2),
          f
      ) # = [beep, beep, ...
      ```
   
   此外还可以进行 merge 和 sync 等多 stream 操作。
   
   优点：
   
   * 抽象强大而理论基础坚实，基于 list 操作和 monad，甚至有利用进程代数的前景
   * 对循环事件支持完美
   * 一次性 stream 退化成 promise，保持抽象的一致性
   * 特别利于动画，有利于之后扩展富交互
   
   缺点：
   
   * 与原生范式相去较远
   * 与 promise 一样，用则全用，混用较困难，与 promise 的关系也需要理清
   * 可选库较少，没有大厂出品
   * 范式差别较大，自己封装原生 API 时实现可能有困难
   
   可选库有：
   
   1. Elm：类似 Haskell 的 DSL，但编译成 js 和 html
     
     优点：
     
     * 有写游戏的例子，说明可以简化相当复杂的交互逻辑
     * 最纯正的有类型的 FRP
     * Time travel 的 debugger 非常 impressive
     
     缺点：
     
     * 因为是另一种语言，lockin 非常明显，各部件交互可能存在问题
     * 相关工具可以想见不行
     
   2. flyd：非常轻量的 js 实现
     
     优点：
     
     * 核心非常轻量，只有 200 行代码
     * 提供了一系列可插拔组件，不满意还可以自写
     
     缺点：
     
     * API 利用闭包传依赖的 stream 而不是值，比较费解
     * 核心有过于精简的风险，对原生 API 的封装情况不明
     
   3. Bacon.js：比较流行和全面的实现，封装了一些原生 API，优缺点有待进一步考察
   4. RxJS：Rx* 家族的 js 版，似乎有争议？有待进一步考察