# 为什么要使用 vite ? 

1. 传统的 html | js | css 是浏览器能识别的语言,可以进行执行,展示
   > 优点: 
    1. 浏览器直接识别，零构建,零依赖
    2. 加载链路最短: 解析HTML -> 加载 css -> 执行 js
   > 缺点:
    1. 没有模块化,多个 script 靠顺序加载,全局作用域污染,只能使用 IIFE 隔离
    2. 语言受限制,浏览器只识别 js TS/JSX/Vue/ 写不了
    3. 没有工程能力,无 tree-shaking, 无压缩,无 hash 指纹
    4. 文件多了请求就多,顺序靠人肉维护,一改就崩
   
2. 使用 webpack 
   > 优点: 
    1. 一切皆模块: js/css/图片/字体
    2. loader 生态把 TS/JSX/Sass/Vue 转成浏览器能识别的代码
    3. 插件体系成熟: HTML注入,代码分割,HMR, 资源拷贝都有现成的方案
    4. 产物能力强: tree-shaking, 压缩,分 chunk ,内容 hash, 长期缓存齐全
    5. 可降级 ES5, 老浏览器兼容好,大型项目基建和生态沉淀深
    6. 工程能力强,分模块,多人开发协作
   > 缺点:
    1. 从入口递归解析整张依赖图,在启动服务,项目越大冷启动越慢,大项目几分钟很常见
    2. HMR 随着模块数变慢: 改一个文件要重算受影响的 chunk, 大项目认更新掉帧
    3. 配置重: entry/output/loader/plugin/splitChunks 自己写,上手成本高
    4. 转译打包主要跑在 Node.js 主线程,大项目 CPU 吃满
   
3. 使用 vite
   > 优点:
    1. dev 不打包业务代码,但是转译: 起 ESM 服务器,浏览器请求谁就及时转谁,冷启动和项目规模解耦
    2. HMR 只动单模块,改哪个文件只重转 哪个,局部更新
    3. 配置轻: TS/JSX/CSS/静态资源/HMR/ 依赖构建全是默认能力
    4. 打包,压缩,tree-shaking,分包,hash 一个都不少
    5. 插件接口兼容 rollup 生态,学习成本低
   > 缺点:
    1. 要求浏览器支持原生 ESM, IE以及老环境不支持
    2. 依赖首次构建有耗时,新增依赖可能触发重新预构建
    3. dev 不打包/ build打包, 两个阶段模型不同,自定义插件要兼顾两头
    4. webpack 有专属的 loader/plugin 深度定制,迁移要重写




# 为什么 vite8 要快
   1. 架构
      vite7: esbuild + rollup(dev 用 esbuild, build 用 rollup , 双引擎)
      vite8: rolldown + Oxc (预构建/打包 rolldown, 转译/压缩 Oxc)
      快在哪: 工具链条统一,不在用两套解析规则打架
   2. 语言
      vite7: rollup 是 js, 跑在 Node.js 主线程, 单线程 + V8引擎
      vite8: rolldown/Oxc 是 Rust, 原生多核并行
      快在哪: 官方说 rolldown 比 rollup 快 10-30倍
   3. 解析
      vite7: esbuild 解析一遍 -> rollup 再解析一遍 -> 压缩再一遍
      vite8: Oxc / rolldown 共享 AST,解析一次贯穿转译,打包,压缩
      快在哪: 少掉重复的 解析 和 AST 往返转换, dev/build 行为一致
   4. 插件
      vite7: 每个 js 插件都要过 js 边界,无过滤手段
      vite8: hook filter/withFilter 提前过滤,只把命中的模块交给 js
      快在哪: 加 filter 减少开销
   5. 运行方式
      vite7: JS 直接在 V8 里执行打包逻辑
      vite8: Rust 编程 .node 原生库,经过 api,执行在 Rust 线程
      快在哪: Rust 性能内存都比 V8 要快