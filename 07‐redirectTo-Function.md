## app.routes.ts

```ts
export const routes: Routes = [
  {
    path: 'course',
    component: Course,
  },
  {
    path: 'old-course',
    redirectTo: (route) => {
      return 'course'
    },
  },
];
```