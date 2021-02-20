# Component Guide

## Atomic Design

Atomic Designを踏襲しますが、だいたいそのまま使うと破綻することが多いので規約化します

| 項目      | Storybook | 汎用性 | コンポーネント外データアクセス | データ注入方法  | 依存コンポーネント   |     | 
| --------- | --------- | ------ | ------------------------------ | --------------- | -------------------- | --- | 
| Pages     | false     | false  | true                           | ×               | Templates, Organisms |     | 
| Templates | false     | false  | false                          | Children        | Organisms            |     | 
| Organisms | true      | false  | true                           | Children, Props | Molecules            |     | 
| Molecules | true      | true   | false                          | Props           | Atoms                |     | 
| Atoms     | true      | true   | false                          | Props           | ×                    |     | 

### atoms
- only use props
- どのコンポーネントにも依存しません
- Storybookで管理します
- 汎用性を考慮すべきです

### molecules
- only use props
- atomsの集合体であり、atomsにのみ依存します
- Storybookで管理します
- 汎用性を考慮すべきです

### organisms
- dependency Injection component
- only use props
- atoms, moleculesにのみ依存します
- molecules, atomsでのみ使用するAPI等からの外部依存データはここで取得します
- Storybookで管理します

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

## ディレクトリ構成

storybook管理化 → `components`
storybookでは管理しない → src直下

みたいな

* src
  * components
    * atoms
    * molecules
    * organisms
  * templates
  * pages

## 参考

- https://qiita.com/oedkty/items/848a1a1b58608c6d212a
- https://qiita.com/Dragon-taro/items/fcba17d2173a1989b457
