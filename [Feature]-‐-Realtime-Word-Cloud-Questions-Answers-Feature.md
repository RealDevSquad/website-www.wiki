# [Feature] - Realtime Word Cloud Questions/Answers Feature

## Backend
### Limitations

- clients array in questions/answers API is limited to single instance of the server, for multiple instance we have to use some other solution to make it work for multiple instances.
```js
let clients: Client[] = [];
```
> file: controllers/questions.ts
```js
let clients: AnswerClient[] = [];
```
> file: controllers/answers.ts
- this feature is made keeping in mind that one event will happen at a time for supporting multiple events we have to make the customizations as per the needed requirments.

## Frontend
