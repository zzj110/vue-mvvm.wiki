1.vuex的五种属性：State、Getter、Mutation、Action、Module

2.vuex的State特性：* vuex就是一个仓库，仓库里面放了很多对象。其中state就是数据源存放地,对应于与一般的vue对象里面的data。
                  * state里面存放的数据是响应式的，vue组件从store中读取数据，若是store中的数据发生改变，依赖这个数据的组件也会发生
                    更新。
                  * 它通过mapState把全局的state和getter映射到当前组件的computed计算属性中。

3.vuex的Getter特性：* getter可以对state进行计算操作，它就是store的计算属性。
                   * 虽然在组件内也可以做计算属性，但是getter可以在多组件之间复用。
                   * 如果一个状态只在一个组件内使用，是可以不用getter。

4.vuex的Mutation特性：* Action类似于mutation，不同在于：action提交的是mutation，而不是直接变更状态；action可以包含任意异步操作。

5.不用vuex带来的问题：* 可维护性会下降，你要想修改数据，你得维护三个地方。
                     * 可读性会下降，因为一个组件里面的数据，你根本就看不到是从哪里来的。
                     * 增加耦合性，大量的上传派发，会让耦合性大大的增加，本来vue用component就是为了减少耦合，现在这么用，和组件化
                       的初衷相背。
