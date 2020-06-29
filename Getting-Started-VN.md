Getting Started
===============

Đây là trang hướng dẫn (không bao gồm các tiểu tiết) cho những tính năng cơ bản nhất của Repeat.

Giao diện
=========

Khi khởi động, chương trình sẽ host một trang web trên máy tại [port 65401](http://localhost:65401). Lưu ý là trang web này chỉ có thể được truy cập từ chính máy chạy chương trình, và sẽ không truy cập được từ các máy khác trong cùng mạng.

** Để có thể truy cập trang web này từ một máy khác, có thể sử dụng [port forwarding](https://en.wikipedia.org/wiki/Port_forwarding)**. Cách đơn giản nhất để sử dụng port forwarding là thông qua [SSH](https://www.ssh.com/ssh/tunneling/example).

Lưu ý là chương trình sẽ tạo một icon ở góc dưới màn hình như hình dưới

![tray_icon](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/tray_icon.PNG)

Có 3 phần chính ở trang chủ của chương trình:

Phần code
---------

Phần này được dùng để viết các task mới và xem code cho các task hiện hành. Xem thêm về các ngôn ngữ lập trình có thể dùng trong Repeat tại trang [[languages|Coding languages]]. Ngôn ngữ lập trình mặc định là "manual". Với ngôn ngữ này, các task mới sẽ được tạo qua giao diện trên trang web như hình sau:

![code_section](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/code_manually_build_section.PNG)

Nếu là một ngôn ngữ lập trình khác thì chương trình sẽ có một phần cửa sổ để viết code với vài tính năng đơn giản:

![code_section](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/code_section.PNG)

### Viết/chỉnh code

Ngôn ngữ lập trình mặc định là "manual". Đây là một cách đơn giản thông qua giao diện web để tạo một task mới mà không cần phải viết code. Nếu như task cần những logic phức tạp hơn, xem thêm trang [[languages|Coding languages]] để đổi qua những ngôn ngữ lập trình khác phù hợp hơn.

Giao diện web có một phần cửa sổ nhỏ với vài tính năng cơ bản để viết code. Tuy nhiên, khi code trở nên phức tạp, bạn có thể sử dụng một chương trình viết code khác (tùy chọn). Để chọn chương trình viết code khác, chỉ cần bấm vào nút chỉnh code ![custom_editor](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/custom_editor.PNG) để mở chương trình edit file mặc định tùy vào đuôi file. Với Java file sẽ có đuôi là .java, còn Python là .py, và C# là .cs.

Khi đã chỉnh code xong, sử dụng nút reload ![reload_editor](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/reload_editor.PNG) để load đoạn code từ file vào trang web.

Phần task
---------

Phần này được sử dụng để quản lý những task hiện hành và xem các hotkey của các task đó.

![task_section](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/task_section.PNG)

Phần log
--------

Phần này để xem các dòng log. Phần này có thể có các dòng log về thông tin thêm từ chương trình, hoặc các lỗi (khi viết code). Hầu hết các lỗi sẽ được hiển thị ở phần này.

![log_section](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/log_section.PNG)

Ghi lại hoạt động máy tính & phát lại
=====================================

Các hoạt động của bàn phím và chuột có thể được ghi lại qua nút bấm trên giao diện web.
![Recording & playback](https://raw.githubusercontent.com/repeats/Repeat/master/demo_record_replay.gif)

Có những lựa chọn sau để phát lại một task đã được ghi lại:
1. Phát lại n lần.
2. Chờ một khoảng thời gian giữa các lần phát lại (trong trường hợp phát lại nhiều lần).
3. Phát lại với tốc độ tùy chỉnh (nếu tốc độ < 1 sẽ là phát lại với tốc độ chậm và ngược lại là nhanh).
4. Chỉ ghi lại click chuột (nghĩa là các di chuyển chuột sẽ không được lưu lại). Điều này có thể sẽ cần thiết để lưu lại các hoạt động trong thời gian dài mà các di chuyển chuột không cần thiết khi phát lại.

Tạo và quản lý task
===================

Để tạo task, sử dụng nút compile ![compile_task](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/compile_task.PNG) để compile code, thêm task ![add_task](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/add_task.PNG) vào nhóm hiện tại (xem thêm phần giới thiệu về nhóm ở dưới).

Sau khi task đã được thêm vào phần task trên giao diện web, bạn có thể thay đổi tên bằng cách bấm vào cột "Name" của dòng task trong bảng. Task cũng có thể được tắt/bật bằng cách bấm vào cột "Enabled" của dòng task trong bảng.

Task có thể được gọi trực tiếp bằng cách bấm trực tiếp vào nút chạy task ![run_task_button](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/run_task_button.PNG). Nút này sẽ hiển thị cửa sổ để hỏi thêm về thông tin chạy task (VD: chạy bao nhiêu lần, thời gian chờ giữa các lần chạy, ...)

Các phương thức để kích hoạt task được điều chỉnh bằng cách bấm vào cột "Activation" của dòng task trong bảng. Xem phần [Task Activation](#task_activation) để biết thêm chi tiết.
![activation_column](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/activation_column.PNG)

Các phương thức kích hoạt task <a name="task_activation"></a>
=============================================================

Có nhiều phương thức để kích hoạt task, và mỗi task có thể có nhiều phương thức để kích hoạt. Mỗi phương thức kích hoạt có điểm mạnh và bất lợi riêng của nó. Vì vậy, chúng ta cần chọn các phương thức kích hoạt cho các task sao cho các task có thể hoạt động và kết hợp với nhau một cách tốt nhất.

Key chain
---------

**A good way to think of key chain is similar to how we press Ctrl+Alt+Del.** Take the key chain "A + B + C" as an example. While pressing a key chain A + B + C, all previous keys must be held down before the next key is pressed (e.g. A must be held down when B is pressed, and A and B must be held down when C is pressed) for the key chain to be registered.

A key chain can have one key (i.e. equivalent to a regular key press), or multiple keys. However, most keyboards can only have certain amount of keystrokes be recognized at once. See [Rollover](https://en.wikipedia.org/wiki/Rollover_(key)) for more details.

For key chain with a lot of keys, considering using key sequence (below) instead.

Key sequence
------------

Key sequence is simply a sequence of keys pressed in an order. For example, "A + B + C" key sequence would be invoked after typing the string "abc". Key sequence is different from key chain that the previous key(s) do not need to be held down when the next key is pressed for the sequence to be registered.

Global key actions
------------------

This invokes the task on all keystrokes events from the keyboard. There are "key pressed" and "key released" events to be listened to.

Shared variable
---------------

Shared variables are variables maintained in the global space. All tasks can read from and write to all shared variables. Assigning a shared variable to task activation means that the task will be invoked when the value of the shared variable is written to (regardless whether the new value is the same as the old value).

This is particularly useful for some common scenarios:
1. One task can invoke another (i.e. by having one task set a variable and configure another task to be invoked on the same variable).
2. An external process can invoke the task without any keyboard or mouse input. Since Repeat binary also acts as a CLI, we can use this to set the value of a shared variable to invoke a task. This can happen in the background, or happen as a network event not triggered by keyboard/mouse.

For more information about usage of shared variables, see [[Shared variables|Shared-variables]] page.

Phrase
------

A phrase is a string when typed will invoke the task. Note that this only applies to type-able strings. This would not work with strings containing empty characters or those that cannot be typed using the keyboard.

Mouse gesture
-------------

Mouse gesture contains several predefined gestures that can be recognized to invoke a task. The default key to start recognizing the mouse gesture is CapsLock. Hold down this key and start drawing using the mouse, then release the key to finish the gesture. If the gesture is recognized, the task will be invoked.

Task Groups
============

Task groups make it easier to manage tasks when there are too many of them. All tasks in a task group can be enabled/disabled together, making it easy to manage. We can quickly switch between task groups using the drop-down on the main page.

![task_groups](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/task_groups.PNG)

Clicking on the task group button (on the left of the drop down) will bring us to the task group page, in which we can rename, enable/disable, add/delete, or rearrange groups.

To move tasks between groups, use the change group button ![change_group](https://raw.githubusercontent.com/repeats/Repeat/master/wiki/change_group.PNG).
