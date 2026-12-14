# Кадр — блог о кино (Vue.js)

Лента рецензий с лайками и боковая панель комментариев к выбранной статье.

## Запуск

Нужен Node.js 18 или новее.

```bash
npm install
npm run dev
```

Приложение откроется на <http://localhost:5173/>.

## Компоненты

| Компонент | Props | data() | События |
|---|---|---|---|
| `ArticleList` | `articles` (Array, обяз.), `selectedId` (Number) | — | `open-comments` |
| `ArticleCard` | `article` (Object, обяз.), `selected` (Boolean) | `likes`, `liked` | `open-comments` |
| `CommentSection` | `title` (String, обяз.), `comments` (Array, обяз.) | `newComment` | `add-comment` |

Статьи, выбранная статья и комментарии хранятся в `App`.
