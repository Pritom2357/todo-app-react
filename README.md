# Todo List

![A list with three open tasks and two finished ones](docs/cover.jpg)

**[Try it live](https://todo-app-react-seven-lemon.vercel.app)**

## The problem

A todo list is only useful if it is still there tomorrow. Many beginner versions lose everything when you refresh the page.

## The solution

- Add a task with a due date.
- Edit it, mark it as done or delete it.
- Hide the finished tasks when the list gets long.
- The list is saved in your browser, so it stays after you close the page. No account is needed.

## The thinking behind it

The form, the list and every single task need the same data. Passing it by hand through every level gets messy, so I used React's **Context**: one shared place that every part can read from and write to.

## Run it yourself

```bash
npm install
npm run dev
```

Built with React, Vite and Tailwind CSS.
