data:Vue实例的数据都保存在data对象中，vue将会递归将data的属性转化为getter/setter,从而让data的属性能够响应数据的变化
`var data = { a: 1 }
// 直接创建一个实例
var vm = new Vue({
  data: data
})
vm.a // -> 1
vm.$data === data // -> true`


created:在模板渲染成html前调用，即通常初始化某些属性值，然后再渲染成视图。计算属性将被混入到Vue实例中。所有的getter和setter的this上下文自动地绑定为vue
`var vm = new Vue({
  data: { a: 1 },
  computed: {
    // 仅读取，值只须为函数
    aDouble: function () {
      return this.a * 2
    },
    // 读取和设置
    aPlus: {
      get: function () {
        return this.a + 1
      },
      set: function (v) {
        this.a = v - 1
      }
    }
  }
})
vm.aPlus   // -> 2
vm.aPlus = 3
vm.a       // -> 2
vm.aDouble // -> 4`

mounted:在模板渲染成html后调用，通常是初始化页面完成后，再对html的dom节点进行一些需要的操作

methods:将被混入到Vue实例中。可以直接通过VM实例访问这些方法，或者在指令表达式中使用。方法中的this自动绑定为vue实例
`var vm = new Vue({
  data: { a: 1 },
  methods: {
    plus: function () {
      this.a++
    }
  }
})
vm.plus()
vm.a // 2`

methods和computed看起来可以做同样的时候，单纯看结果两种方式确实是相同的。
不同的是计算属性是基于它们的依赖进行缓存的。计算属性只有在它的相关依赖发生改变时才会重新要求值。这就意味着只要message还没有发生改变，多次访问reversedMessage计算属性会立即返回之前的结果，而不必再次执行函数。相对而言，只要发生渲染，method调用总会执行该函数

watch:一个对象，键是需要观察的表达式，值是对应回调函数。值也可以是方法名，或者包含选项的对象。vue实例将会在实例化时调用$watch(),遍历watch对象的每一个属性。
`var vm = new Vue({
  data: {
    a: 1,
    b: 2,
    c: 3
  },
  watch: {
    // 监控a变量变化的时候，自动执行此函数
    a: function (val, oldVal) {
      console.log('new: %s, old: %s', val, oldVal)
    },
    // 深度 watcher
    c: {
      handler: function (val, oldVal) { /* ... */ },
      deep: true
    }
  }
})
vm.a = 2 // -> new: 2, old: 1`

vuex可以理解为一种开发模式或框架。比如PHP有thinkphp,java有spring等。通过状态（数据源）集中管理驱动组件的变化（好比spring的IOC容器对bean进行集中管理）。应用级的状态集中放在store中；改变状态的方式是提交mutations,这是个同步的事物，异步逻辑应该封装在action中
