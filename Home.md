『Webサイト高速化のための 静的サイトジェネレーター活用入門』のサポートwiki です。  
変更等があれば追加していきます。


### P.38　スターターのindex.js 他
［2020年5月25日追加］

スターター「gatsby-starter-hello-world」のindex.jsのコードを始め、公式のドキュメントの修正が行われています。  
本書では変更前のコードに沿って解説しています。

変更前：
~~~
import React from "react"

export default () => <div>Hello world!</div>
~~~

変更後：
~~~
import React from "react"

export default function Home() {
  return <div>Hello world!</div>
}
~~~

https://github.com/gatsbyjs/gatsby-starter-hello-world/commit/2a58b4026ea38d6e7e5a145fe019ddc6bfbf61ad

これは、以下の対応によるものです。

https://github.com/gatsbyjs/gatsby/issues/23575


そのため、本書のコードもfunctionの形にするか、

~~~
const Component = () => {}
export default Component
~~~

の形に修正していただくことをおすすめします。
お手数をおかけして申し訳ありません。

修正済のプロジェクト： https://github.com/ebisucom/essentials/commit/01314624ded989ab40776b7c828bbc63670a0f2c
