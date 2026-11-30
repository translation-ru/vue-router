# Конфигурация %{#configuration}%

Взгляните на все существующие параметры конфигурации с соответствующими **значениями по умолчанию**:

```ts
import VueRouter from 'vue-router/vite'

VueRouter({
  // как и какие папки сканировать на наличие файлов
  routesFolder: [
    {
      src: 'src/pages',
      path: '',
      // переопределить глобальные параметры
      exclude: excluded => excluded,
      filePatterns: filePatterns => filePatterns,
      extensions: extensions => extensions,
    },
  ],

  // какие файлы следует считать страницами
  extensions: ['.vue'],

  // какие файлы включить
  filePatterns: ['**/*'],

  // какие файлы исключить из сканирования
  exclude: [],

  // где генерировать типы
  dts: './typed-router.d.ts',

  // как генерировать названия маршрутов
  getRouteName: routeNode => getFileBasedRouteName(routeNode),

  // язык по умолчанию для пользовательских блоков <route>
  routeBlockLang: 'json5',

  // как импортировать маршруты; также может быть строкой
  importMode: 'async',

  // относительно чего задаются пути
  root: process.cwd(),

  // параметры парсера путей
  pathParser: {
    // должен ли `users.[id]` быть распарсенным как `users/:id`?
    dotNesting: true,
  },

  // обработка завершающего слэша в экспериментальном резолвере: 'always', 'never', или 'ignore'
  trailingSlash: 'never',

  // отслеживать изменения в папках маршрутов во время разработки
  // отключено по умолчанию, когда задана переменная окружения `CI`
  watch: !process.env.CI,

  /*
   * сопоставлять пути с учётом регистра (только для экспериментального резолвера)
   * символы в процентном кодировании должны использовать шестнадцатеричные цифры в верхнем регистре (`%C3%A9`)
   */
  caseSensitive: false,

  // расширить отдельный маршрут
  async extendRoute(route) {
    // ...
  },

  // изменить маршруты перед записью
  async beforeWriteFiles(rootRoute) {
    // ...
  },
})
```

## SSR %{#SSR}%

Может потребоваться отметить `vue-router` как `noExternal` в вашем `vite.config.js` в режиме разработки:

```ts{7}
import { defineConfig } from 'vite'
import Vue from '@vitejs/plugin-vue'
import VueRouter from 'vue-router/vite'

export default defineConfig(({ mode }) => ({
  ssr: {
    noExternal: mode === 'development' ? ['vue-router'] : [],
  },
  plugins: [VueRouter(), Vue()],
}))
```
