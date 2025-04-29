## The playback speed menu and the page scroll together, making it difficult to view options #21169

### Description & Requirements

This issue can be found at [Issue #17697](https://github.com/wordpress-mobile/WordPress-Android/issues/17697). It is an enhancement to an existing feature. The problem was related to how scheduled posts were presented. Previously, the application only displayed the date when specific posts would be published. As a result, users requested that the time of publication also be displayed.
<br>

<img width="319" alt="scheduling_a_post" src="https://github.com/user-attachments/assets/922731b3-777c-483b-a4f8-16c23f24a092" />

<br>

### Design of the fix

On this issue the problem was clear to the group: the function responsible for displaying date information was only showing the day and month. We reached this conclusion after selecting the issue and attempting to reproduce it. When a user schedules a post, they need to select a time for publishing, so that information is available; it simply wasn't being displayed.  
<br>

<img width="319" alt="scheduling_a_post" src="https://github.com/user-attachments/assets/fdba9098-3df1-408a-8988-6319a162a478" />

<br>
<br>

Our next step was to examine the project files and locate the specific function we were looking for. This turned out to be the most challenging part of solving the issue. Since this is a well-established project, it contains numerous code files. Although they are well-organized and structured, since we were newcomers to the project we found it difficult to navigate and quickly identify what they need.

We began by trying to find the page where the scheduled posts were listed, as that was the source of our problem. Once we identified that, we were able to resolve the issue easily. This was the result:
<br>

<img width="306" alt="scheduledpost-withtime" src="https://github.com/user-attachments/assets/d36a51d0-a1e0-46f2-8125-d9cb0474af9d" />

<br>
<br>

### Changes to the source code files

The fix was applied to one source code file `WordPress/src/main/java/org/wordpress/android/ui/posts/PostUtils.java`

<img width="1153" alt="Screenshot 2025-04-29 at 12 08 26" src="https://github.com/user-attachments/assets/8148aea8-b587-4243-bf3c-bf9e48d9dd03" />

<br>
<br>

Now, instead of only displaying the abbreviated date, the date and time are always shown.

