# 宝塔 Nginx 伪静态转换与站长 SEO 规则实战指南（.htaccess 迁移 / 301 / 410 死链）

在网站从传统 Apache 虚拟主机迁移到云服务器（宝塔面板 + Nginx 环境），或者进行老站 SEO 改版、清理历史死链时，Nginx 规则编写是最核心的一环。如果伪静态或状态码配置不当，轻则全站内页报 `404 Not Found`，重则导致域名权重分散或被搜索引擎判定为软 404（Soft 404）。

本指南梳理了 **Apache `.htaccess` 迁移 Nginx 伪静态、主流建站程序标准路由、HTTPS/主域名 301 规范化、410 死链治理及静态资源防盗链** 的完整工作流。

---

## 一、Apache `.htaccess` 与 Nginx 伪静态语法核心差异

Nginx 默认不会扫描和解析网站目录下的 `.htaccess` 文件，所有路由重写必须显式写入站点的 Nginx 配置块：

| 常见需求 | Apache (`.htaccess`) | Nginx / 宝塔伪静态推荐写法 |
| :--- | :--- | :--- |
| **单入口 MVC 路由** | `RewriteCond %{REQUEST_FILENAME} !-f`<br>`RewriteCond %{REQUEST_FILENAME} !-d`<br>`RewriteRule ^(.*)$ index.php?s=/$1 [QSA,L]` | `location / { try_files $uri $uri/ /index.php?s=$uri&$args; }` |
| **文章详情正则重写** | `RewriteRule ^news/([0-9]+)\.html$ show.php?id=$1 [L]` | `rewrite ^/news/([0-9]+)\.html$ /show.php?id=$1 last;` |
| **旧路径 301 永久重定向** | `RewriteRule ^old/(.*)$ https://www.srzxkj.com/$1 [R=301,L]` | `rewrite ^/old/(.*)$ https://www.srzxkj.com/$1 permanent;` |
| **废弃目录返回 410 Gone** | `RewriteRule ^sites/(.*)$ - [G,L]` | `if ($uri ~* "^/sites(?:/|$)") { return 410; }` |
| **自定义 404 页面** | `ErrorDocument 404 /404.html` | `error_page 404 /404.html;` |

---

## 二、使用在线工具在浏览器本地一键转换 `.htaccess`

无需手工逐行改写正则分组或担心语法报错，可直接使用纯前端运行的 [Apache .htaccess 转 Nginx 伪静态与宝塔规则生成器](https://www.srzxkj.com/tools/nginx-rewrite/)（100% 浏览器本地计算，不上传任何配置文本）：

1. 打开 [Nginx 伪静态与宝塔规则生成器](https://www.srzxkj.com/tools/nginx-rewrite/)。
2. 在左侧输入框粘贴原有的 `.htaccess` 规则（默认勾选「优先合并为 `try_files`」以获得更佳高并发性能），右侧会实时输出标准 Nginx 配置及注意事项提醒。
3. 若无现成 `.htaccess` 文件，可切换到顶部的 **「宝塔主流 CMS 伪静态模板库」**，一键获取 **WordPress、帝国CMS (EmpireCMS)、ThinkPHP 5/6/8、Laravel/前端 SPA、Typecho、PbootCMS、Z-BlogPHP、Discuz! X** 的验证模板。
4. 点击「一键复制规则」，粘贴至 **宝塔面板 → 网站 → 设置 → 伪静态** 保存即可（注意不要在宝塔伪静态框外层重复包裹 `server {}`）。

---

## 三、站长 SEO 必配的 301 集中权重与 410 死链清理规则

切换到工具的 **「301跳转 / 410死链 / 防盗链生成」** 选项卡，填入主域名即可可视化导出以下生产级配置：

### 1. 强制 HTTPS + 主域名 301 规范化
避免 `http://`、`https://`、裸域名与 `www` 子域名并存造成收录分散，采用变量合并判断实现单跳 `301` 直达目标主域：

```nginx
set $redirect_canonical 0;
if ($scheme = http) { set $redirect_canonical 1; }
if ($host = 'example.com') { set $redirect_canonical 1; }
if ($redirect_canonical = 1) {
    return 301 https://www.example.com$request_uri;
}
```

### 2. 改版废弃目录统一返回 `410 Gone`
当老站下线成千上万条无用目录或历史死链时，**切忌全部 301 跳转到首页**。使用 `410 Gone` 能明确通知百度与 Google 蜘蛛立即将失效 URL 从索引库移除并释放抓取配额：

```nginx
if ($uri ~* "^/(?:old-news|archive-2019|sites)(?:/|$)") {
    return 410;
}
```

### 3. 图片防盗链与上传目录禁 PHP 执行
同时保护服务器带宽与网站安全，放行自家域名与主流搜索引擎蜘蛛，并封堵上传目录 WebShell 执行风险：

```nginx
# 采用 server 阶段 $uri 拦截，优先于宝塔 enable-php.conf 执行并防 .php/1.jpg PATHINFO 绕过
if ($uri ~* "^/(?:uploads|upload|attachment|d/file)/.*\.php(?:/|$)") {
    return 403;
}
```

---

## 四、相关工具与完整排障参考

- **在线规则生成工具**：[Apache .htaccess 转 Nginx 伪静态与宝塔规则生成器](https://www.srzxkj.com/tools/nginx-rewrite/)
- **更多站长与开发效率工具**：[卓翔工具官网总入口](https://www.srzxkj.com/) ｜ [站长与开发者在线工具专区](https://www.srzxkj.com/tools/)
- **详细排障图文教程**：[宝塔面板 Apache .htaccess 转 Nginx 伪静态规则实战指南](https://jishu.srzxkj.com/jishujingyan/2204.html)
- **上线后状态码与收录巡检**：[SEO 综合信息查询工具](https://seo.srzxkj.com/)
