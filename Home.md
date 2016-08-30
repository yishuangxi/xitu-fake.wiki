Welcome to the xitu-fake wiki!

## 页面接口
### 首页: 
* 路由：/
* html: index.html（未登录），index-login.html（已登录）

### 用户个人主页：
* 路由：/user/user_id, 其中user_id是用户id，整数
* html: user.html

## API接口
### 获取文章列表接口
* GET  /api/articles?last_one=0&count=10&cate_id=1
* 说明：last_one: 上一条文章id，默认值为0；count: 每一页数据条数，默认值为10； cate_id：分类id，默认值为空，即不按照文章分类查询进行查询
* 成功：{msg: "",code: 1,data: [{user_id: 100000,figure: "http://ac-mhke0kuv.clouddn.com/5371f4d4420cec838475.jpg?imageView/2/w/800/h/600/q/80/format/jpeg",title: "技术正宗与野路子1",created_at: "2016-08-20 10:10:13",updated_at: "2016-08-20 10:10:20",tag: "技术",link: "http://gold.xitu.io/post/57ab4bd32e958a0066cf7041",cate_id: 1,type: "1",id: 100000,desc: "文章描述1"}]}
* 失败：{code: 0, msg: "失败提示信息"}

