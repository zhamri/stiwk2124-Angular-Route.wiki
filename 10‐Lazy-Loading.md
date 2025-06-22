## app.routes.ts
```ts
  {
    path: 'about',
    loadComponent: () => import('./about/about').then(zhamri => zhamri.About),
  },
```