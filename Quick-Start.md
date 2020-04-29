
# 快速开始

## 静态托管

请先获得一个静态页面托管平台，如：

- FTP
  - [FC2 Homepage](http://web.fc2.com/manager/)
  - [Ninja Homepage](https://www.ninja.co.jp/hp/) 全日语界面
- Git
  - [Github Pages](https://github.com/) 目前国内访问略慢
  - [Gitlab Pages](https://docs.gitlab.com/ee/user/project/pages/)

等等……

如果不了解 Git 系统不建议专门研究，它对于我们的目的而言太复杂了 233

## 配置站点

下载解压后使用文本编辑软件（最基础的记事本即可，个人使用 [Sublime Text](https://www.sublimetext.com/)）打开 `source\data.js`，按照如下说明编辑**设置区域**。

如果原本有单引号 `''`，请在内部进行填写，切勿删除、换行！

> **打折科普**：双斜线 `//` 表示本行其后内容为注释；后文所说“注释此行”即在该行开头加上 `//`。

- `title`：标题
- `author`：作者（**必填**）
- `description`：描述（即自我介绍、签名等），支持 `HTML`
- `hue`：站点主色调；请填写0-359之间的整数，对应如下，默认为 `20`
- `font`: 站点字体风格，可选衬线体（填入 `serif`）或非衬线体（填入 `sans-serif`），亦可按你知道的 CSS 规则填写字体名称列表（不知道的话还是二选一吧）
- `footerlinks`：底部链接；如不需要请保持原状，如需加入，请复制注释行，删去双斜线，在引号内填入信息，如：


```
		{name: 'AO3', link: 'https://archiveofourown.org/users/fiammanda'},
		{name: 'Lofter', link: 'https://fiammanda.lofter.com'},
```

这样就完成了配置。

## 更新文章

更新文章需要两步。

**首先，填写文章信息。**

仍然打开 `source\data.js`，修改**更新区域** `const works = [` 之后的内容，格式如下：

```
	{ date:'20100101', title:'初次更新',
	  fandom:'Devil May Cry', pairing:'双子', rating:'Explicit',
	  note:'作者有话说',
	  summary:'我 CP szd。' },
```

其中：

- `date`：更新日期（**必填**），形如 `yyyymmdd` 八位数字；OMO 模板要求日期必须唯一，不可在同一日发布一篇以上
- `title`：标题（**必填**）
- `fandom`：原作
- `pairing`：CP（角色）
- `rating`：分级
- `note`：说明，可填入警告等，支持 `HTML`
- `rating`：简介，支持 `HTML`

未来更新将以上四行复制于 `const works = [` 之后，删去不需要的要素即可。

**首先，加入文章内容。**

复制 `new.html` 文件，将文件名修改为之前填好的更新日期，打开，将内容复制于 `<xmp>` 和 `</xmp>` 之间。

内容支持基础 `markdown` 语法；如果此前从未了解，可以参考如下说明：

> \*\***粗体**\*\* \**斜体*\*
>
> \!\[\图片说明]\(图片地址\)
>
> # \# 全文标题
>
> ## \#\# 章节标题
>
> > \> 引用
> \-\-\- //分隔线
>
> ---

如不了解，请勿改动 `<xmp>` 和 `</xmp>` 之外的内容。

