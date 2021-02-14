# Component Guide

## Atomic Design



### atoms
- only use props
- どのコンポーネントにも依存しません

### molecules
- only use props
- atomsの集合体であり、atomsにのみ依存します

### organisms
- dependency Injection component
- only use props
- atoms, moleculesにのみ依存します
- 汎用性を考慮すべきです
- molecules, atomsでのみ使用するAPI等からの外部依存データはここで取得します

### templates
- styling component
- only use children, no use props
- 原則として、どのコンポーネントにも依存しません。ヘッダーやフッターなど各ページ共通するコンポーネントに限り、依存を許可します。
  - ex) place単品取得、ユーザープロフィール取得

### pages
- dependency Injection component
- unique component. Don't consider generality.
- どのコンポーネントに依存しても構いません
-  pages傘下の複数のコンポーネントで使用するAPI等からの外部依存データはここで取得します
  - ex) place一覧、ユーザー一覧

## 参考

- https://qiita.com/oedkty/items/848a1a1b58608c6d212a
- https://qiita.com/Dragon-taro/items/fcba17d2173a1989b457
