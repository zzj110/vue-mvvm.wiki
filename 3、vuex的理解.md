1.vue的五种属性：State、Getter、Mutation、Action、Module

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

axios相关配置属性：
`url`是用于请求的服务器URL

`method`是创建请求时使用的方法,默认是get

`baseURL`将自动加在`url`前面，除非`url`是一个绝对URL。它可以通过设置一个`baseURL`便于为axios实例的方法传递相对URL

`transformRequest`允许在向服务器发送前，修改请求数据，只能用在'PUT','POST'和'PATCH'这几个请求方法

`headers`是即将被发送的自定义请求头
headers:{'X-Requested-With':'XMLHttpRequest'},

`params`是即将与请求一起发送的URL参数，必须是一个无格式对象(plainobject)或URLSearchParams对象
params:{
ID:12345
},

`auth`表示应该使用HTTP基础验证，并提供凭据
这将设置一个`Authorization`头，覆写掉现有的任意使用`headers`设置的自定义`Authorization`头
auth:{
username:'janedoe',
password:'s00pers3cret'
},

'proxy'定义代理服务器的主机名称和端口
`auth`表示HTTP基础验证应当用于连接代理，并提供凭据
这将会设置一个`Proxy-Authorization`头，覆写掉已有的通过使用`header`设置的自定义`Proxy-Authorization`头。
proxy:{
host:'127.0.0.1',
port:9000,
auth::{
username:'mikeymike',
password:'rapunz3l'
}
},











