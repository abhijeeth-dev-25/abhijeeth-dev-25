<p><img src="./assets/profile.svg" width="100%" alt="Abhijeethkar Geddam — Full-stack developer in Hyderabad, India"></p>

I build **developer tools** and **real-time web apps**. I use TypeScript for React interfaces, Node.js APIs and extensions for VS Code and Chrome.

[**Email**](mailto:abhijeethkar.geddam.dev@gmail.com) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/abhijeethkar-geddam/) &nbsp;·&nbsp; [**Portfolio source**](https://github.com/abhijeeth-dev-25/portfolio)

## <img src="./assets/pulse.svg" width="29" height="29" align="absmiddle" alt=""> &nbsp;JS Pulse &amp; C-Pulse

I built two VS Code extensions to watch linked lists and trees change one operation at a time. [JS Pulse](https://github.com/abhijeeth-dev-25/js-pulse) traces JavaScript assignments with Babel. [C-Pulse](https://github.com/abhijeeth-dev-25/C-pulse) tracks pointer writes, allocations and frees in C.

<a href="https://github.com/abhijeeth-dev-25/js-pulse/blob/47f3c5819376d6ebb405c9ee5fbbdd77e3a32eeb/examples/linked-list-append.js#L5-L19"><img src="./assets/linked-list.svg" width="100%" alt="JS Pulse example. The list starts with A. Each append links B, C and finally D to the tail. Open the JavaScript example."></a>

<details>
<summary><strong>From source code to a graph</strong></summary>

In JS Pulse, the [tracer](https://github.com/abhijeeth-dev-25/js-pulse/blob/47f3c5819376d6ebb405c9ee5fbbdd77e3a32eeb/src/engine/tracer.ts#L93-L114) records a write like `node.next = other`. To draw an earlier step, the [React Flow view](https://github.com/abhijeeth-dev-25/js-pulse/blob/47f3c5819376d6ebb405c9ee5fbbdd77e3a32eeb/webview-ui/src/App.tsx#L67-L201) replays events up to that point and keeps only the nodes reachable from a tracked variable.

C-Pulse collects events differently. I [instrument a temporary copy](https://github.com/abhijeeth-dev-25/C-pulse/blob/498265c42a4b276470bd631dbfdbff658aac3074/src/CLiveRunner.ts#L27-L49) of the source before compiling it with GCC. The program streams [newline-delimited JSON over local TCP](https://github.com/abhijeeth-dev-25/C-pulse/blob/498265c42a4b276470bd631dbfdbff658aac3074/src/CLiveServer.ts#L29-L72) to the extension.

</details>

## <img src="./assets/menu.svg" width="29" height="29" align="absmiddle" alt=""> &nbsp;MenuDot

I built a [QR ordering backend](https://github.com/abhijeeth-dev-25/menudot-backend) with Express and MongoDB. When the kitchen updates an order, [Socket.IO rooms](https://github.com/abhijeeth-dev-25/menudot-backend/blob/db3416a5803779b8ac186ae75cb59a0981b9ab14/src/utils/socket.js#L198-L210) route the new status to the restaurant dashboard and the diners at that table.

<details>
<summary><strong>Handling repeat saves in the kitchen</strong></summary>

The [order service](https://github.com/abhijeeth-dev-25/menudot-backend/blob/db3416a5803779b8ac186ae75cb59a0981b9ab14/src/services/restaurant/order.service.js#L20-L47) checks the old and new status. Only a change to `completed` triggers the [inventory service](https://github.com/abhijeeth-dev-25/menudot-backend/blob/db3416a5803779b8ac186ae75cb59a0981b9ab14/src/services/restaurant/inventory.service.js#L114-L167), which multiplies the quantity of each ingredient by the number of portions. Saving an already completed order again skips the deduction.

</details>

## <img src="./assets/career.svg" width="29" height="29" align="absmiddle" alt=""> &nbsp;CareerDot

My [Chrome extension](https://github.com/abhijeeth-dev-25/CareerDot) compares job descriptions with a profile stored locally. The [matching rules](https://github.com/abhijeeth-dev-25/CareerDot/blob/b2020aa96134ca89cf204c862b2fc2604fd9ab91/src/features/radar/matching.ts#L49-L102) separate required skills from preferences. The [React panel](https://github.com/abhijeeth-dev-25/CareerDot/blob/b2020aa96134ca89cf204c862b2fc2604fd9ab91/src/features/radar/RadarSection.tsx#L1104-L1123) shows what matches and what’s missing.

<details>
<summary><strong>Testing simultaneous alarms</strong></summary>

Each reminder has an [execution key](https://github.com/abhijeeth-dev-25/CareerDot/blob/b2020aa96134ca89cf204c862b2fc2604fd9ab91/src/features/scheduler/executor.ts#L200-L217) based on the task and scheduled time. The [scheduler](https://github.com/abhijeeth-dev-25/CareerDot/blob/b2020aa96134ca89cf204c862b2fc2604fd9ab91/src/shared/storage/controller.ts#L1824-L1841) checks for an existing run before sending a notification.

In a [Vitest regression test](https://github.com/abhijeeth-dev-25/CareerDot/blob/b2020aa96134ca89cf204c862b2fc2604fd9ab91/tests/unit/scheduler-alarms-execution.test.ts#L89-L123), I fire the same alarm twice with `Promise.all` and check that only one notification appears. I then run the reminder manually to verify it still works.

</details>

---

<sub>B.Tech in Computer Science · CMR College of Engineering and Technology · Class of 2027</sub>
