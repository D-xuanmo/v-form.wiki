## 简介
> `VFrom` 主要是基于 `Vue2.x` + `Vant-UI 2.x` 实现的动态表单组件，通过 JSON 配置生成

## 组件特色
* 目前已经集成的组件（Address/Checkbox/DatePicker/Input/Radio/Select/Text/Switch/Upload），组件不满足的情况可自定义开发组件注入或者使用 `slot` 的形式进行实现
* 校验规则已经集成 `VeeValidate` 插件，也可以自定义扩展校验规则，参考资料 [https://logaretm.github.io/vee-validate](https://logaretm.github.io/vee-validate)
* [在线演示，可编辑](https://codesandbox.io/s/v-formshili-3hs2c)
* [在线演示，不可编辑，移动端](https://assets.xuanmo.xin/v-form)

## 语法约定
* `Mixin` 公用方法使用 `__` 作为前缀
* 事件传递使用 `e__` 作为前缀
* `@` 为组件校验规则保留关键字

## 使用组件
### 安装组件
```bash
# 推荐使用 yarn 安装，使用 npm 可能会存在依赖不全的情况
$ yarn add @xuanmo/v-form
```

### 项目中引入组件并启用
```js
import VForm from '@xuanmo/v-form'
import '@xuanmo/v-form/packages/style/index.less'

// 不经过编译引入方式（不推荐）
// import VForm from '@xuanmo/v-form/dist/v-form.umd.min.js'
// import '@xuanmo/v-form/dist/index.css'

// 覆盖变量引入此文件替换变量即可，可参考文件：https://github.com/D-xuanmo/v-form/blob/master/example/assets/style/var.less
// import '@xuanmo/v-form/packages/style/var.less'

// 注册组件
/**
 * 设置地址选择组件数据 JSON，组件默认不注册数据
 * 如果需要自定义数据，参考此文件结构即可
 */
import ADDRESS_JSON from '@xuanmo/v-form/packages/Address/data.json'
Vue.use(VForm, {
  addressJSON: ADDRESS_JSON
})

// 设置防抖时间，默认200ms
Vue.use(VForm, {
  debounceTime: 200
})
```

### 修改打包配置（注：如果组件引入采取非编译之后的包，需要执行这一步，很重要！！！）
```js
// vue.config.js
module.exports = {
  transpileDependencies: [
    '@xuanmo/v-form'
  ]
}
```

## 组件配置数据格式
### 组件默认的数据格式
```js
```
