## The playback speed menu and the page scroll together, making it difficult to view options #21169

### Description & Requirements

This issue is detailed in [Issue #21169](https://github.com/wordpress-mobile/WordPress-Android/issues/21169). It was a bug in the application where, on the preview page, the playback speed menu options for audio scrolled along with the background page. This made it difficult for users to select playback speeds.

Before we implemented our solution, this is how the preview page behaved:
<br>

[scroll_not_working.webm](https://github.com/user-attachments/assets/a06227d6-b0ca-4f76-8267-34300bf26412)

<br>

### Design of the fix

This was our first issue that we solved in the application, which is why it took us the longest to resolve. It was during this process that we made our initial contact with the source code and learned how it was organized. At first, understanding how the functionalities were developed proved to be a significant challenge for us.

Initially, we believed that the solution to our problem would involve locating the preview code, then finding the code related to the audio block, and finally identifying the specific menu that caused the scrolling issue. We thought we could simply disable background page scrolling whenever that pop-up menu was opened. However, despite our efforts, we could never locate that menu, leading us to conclude that it is likely embedded within the audio block widget. Consequently, we had to abandon our first approach.

In subsequent attempts to fix the issue, we focused on examining the files to understand their functions better and to explore alternative ways to resolve the bug. Eventually, we discovered a file specifically designed to handle nested scrolls, which was exactly our problem. However, this file did not resolve our issue, but it did lead us to our eventual solution. The result was:
<br>

[scroll_working.webm](https://github.com/user-attachments/assets/e4730b3f-0c93-430f-bc2f-2b5305417c85)

<br>
<br>

### Changes to the source code files

The fix was applied to one source code file `WordPress/src/main/java/org/wordpress/android/widgets/NestedWebView.kt`

<img width="1153" alt="fixed_code" src="https://github.com/user-attachments/assets/e01af0a0-73ac-43fb-8f48-46914495d274" />

<br>
<br>

The issue was that a particular variable was initialized to true, which allowed for nested scrolling. This caused the two widgets to scroll simultaneously. We changed the variable to false to prevent this behavior. Now, when we want the two widgets to scroll together, we need to set the variable back to true. 

To assess the impact of these changes, we thoroughly explored the application and its functionalities to check for any unexpected issues. Fortunately, there were none, and we successfully solved the problem.


