# Welcome to the WEB_ICP5 wiki!

[-> Github ICP5 link](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-tdctkz)

## Angular

[documents](https://github.com/tdctkz/WEB_ICP5/tree/main/documents)

[sources](https://github.com/tdctkz/WEB_ICP5/tree/main/sources)

## Task: To-do and countdown timer application
 Develop a todo list application and a basic countdown timer application using Angular (not AngularJS) elements which are discussed and used in Use Case. The objective of Countdown Timer is to provide a continuously decrementing display of the months, days, hours, minutes, and seconds to a user entered event. If possible, combine both the To-do and Countdown Timer in a single application.

***

 I created the combination angular application with a new [Todos](https://github.com/tdctkz/WEB_ICP5/tree/main/sources/src/app) component using the 'ng generator component' for both the To-do and Countdown Timer in a single application.

To use the To-do application, I need to specify the task and the time to finish the task, and I must save it. This saved task then appears in an array of tasks that I can add or delete using selective options.

In the countdown timer task, the user specifies a date, and using the date function of Javascript, we calculate the difference between the date specified by the user and today's date and divide that difference into days, hours, minutes, and seconds.

Todos.component.html contains the HTML for the application, while todos.css contains CSS. Todos.ts is a typescript file that describes the behavior of the application. It contains the functions for the operations performed in the application.

### Source code:

[todos.component.css](https://github.com/tdctkz/WEB_ICP5/blob/main/sources/src/app/todos/todos.component.css)

[todos.component.html](https://github.com/tdctkz/WEB_ICP5/blob/main/sources/src/app/todos/todos.component.html)

[todos.component.spec.ts](https://github.com/tdctkz/WEB_ICP5/blob/main/sources/src/app/todos/todos.component.spec.ts)

[todos.component.ts](https://github.com/tdctkz/WEB_ICP5/blob/main/sources/src/app/todos/todos.component.ts)

