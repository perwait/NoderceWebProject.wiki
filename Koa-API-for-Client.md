# Koa API for Client
## HOST : "http:localhost"
## charset ： “UTF-8”

### 获取个人主页
#### `GET myIndex/:uid/:page`
##### `params` 参数 `uid` 用户ID / `page` 主页文章的页码

### 导航条上推荐的目录
#### `GET topThemeList`

### 获取文章内容
#### `GET artcle/:tid/:pid`
##### `params`参数 `tid` 主题类目ID / `pid` 文章ID

### 获取文章的回复内容
#### `GET reply/:tid/:pid/:page`
##### `params`参数 tid 主题类目ID / `pid` 文章ID / `page` 回复列表的页码

### 获取 主题 名称 和文章数量
#### `GET themeName/:tid`

### 获取 指定主题的 文章
#### `GET artcleList/:tid/:page`
##### `params`参数 `tid` 主题类目ID / `page` 主题内所有文章的页码

### 获取 最新文章 列表
#### `GET newArtcle/:page`
##### `params` 参数 `page` 文章页码

### 获取 主题类别 列表
#### `GET allTheme/:page`
##### `params` 参数 `page` 所有主题类目页码

### 登录
#### `POST login`
##### 参数 `username` 必须
##### 参数 `password` 必须

***
## 这后面的请求 全部需要登录状态下进行
### 验证是否有登录`session`
#### `POST *`

### 获取上传凭证
#### `POST getUploadToken`

### 创建类目
#### `POST createTheme`
##### 参数 `titleName` 必须

### 创建文章
#### `POST createArtcle`
##### 参数 `titleName` 必须
##### 参数 `titleContext` 必须
##### 参数 `refer` 必须
##### 参数 `tid` 必须

### 回复指定的文章
#### `POST reply`
##### 参数 `reply` 必须
##### 参数 `tid` 必须
##### 参数 `pid` 必须


