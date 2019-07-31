# Backend issues

```
(node:63377) DeprecationWarning: Mongoose: `findOneAndUpdate()` and `findOneAndDelete()` without the `useFindAndModify` option set to false are deprecated. See: https://mongoosejs.com/docs/deprecations.html#-findandmodify-
```

위와 같은 경고 때문에 category model에 아래와 같이 추가

```
mongoose.set('useFindAndModify', false);
```
