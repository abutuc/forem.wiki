# The issue
Currently forem supports an auto-save draft feature that allows users to save their content without creating a specific draft, allowing them to navigate in the app freely and returning to the post editor and continue to edit the content of the post where they previously left off. However, in the [issue](https://github.com/forem/forem/issues/21767) opened by @ZeMendes17, it is reported that the data associated with this auto-save feature is kept, as local storage, even after the user logs out of the account, meaning that if another user logs in the app, using the same computer, then the auto-saved content will be shown to the new user, which poses a security and privacy threat.

# Requirements
As a user, I expect my auto-saved content to be kept secure and confidential until I post.

# Design of the fix
Since this problem is tightly associated to the user log out flow, the most simple and straightforward fix would be to include a local storage clearing logic on signing out, since the data stored inside this local storage is not being used in later flows.

![removed_local_storage](https://github.com/user-attachments/assets/9a834275-c2cf-4107-b879-fcce1025dbf0)

# Source code files
The source file modified on this issue was:
* app/javascript/article-form/articleForm.jsx
* app/views/users/signout_confirm.html.erb
* cypress/e2e/seededFlows/loginFlows/userLogout.spec.js

# Fix source code
We first detected the source code responsible for triggering the signing out flow:

```html
<!-- app/views/users/signout_confirm.html.erb -->
<% title t("views.users.signout.meta.title", community: community_name) %>
<div class="signout_confirm-wrapper">
  <h1 class="fs-2xl mb-2">
  <%= t("views.users.signout.heading") %>
  </h1>
 <%= form_tag destroy_user_session_path, method: :delete do %>
    <button class="crayons-btn crayons-btn--l">
      <%= t("views.users.signout.yes") %>
    </button>
  <% end %>

</div>
```

This code was triggering a DELETE method and a subsequent destroy method on the server side. Since we needed to clear the local storage on the client side, we added the following script tag code to the `signout_confirm.html.erb` file:

```html
+ <script>
+ function clearLocalStorageBeforeSignout(event) {
+   event.preventDefault();
+
+   localStorage.clear();
+  document.getElementById('signout-form').submit();
+ }
+ </script>
```

Which would be triggered by the `onclick` event of the `t("views.users.signout.yes")` button of the `signout_confirm.html.erb` file:
```html
  <%= form_tag destroy_user_session_path, method: :delete, id: "signout-form" do %>
+    <button class="crayons-btn crayons-btn--l" onclick="clearLocalStorageBeforeSignout(event)">
       <%= t("views.users.signout.yes") %>
     </button>
  <% end %>
```

However, this fix was not solving the problem completely. Although it was successfully clearing the local storage, there was an event listener active that on component unload of `articleForm.jsx` was invoking the `localStoreContent` method:

```js
  localStoreContent = () => {
    const { version, title, tagList, mainImage, bodyMarkdown } = this.state;
    const updatedAt = new Date();
    localStorage.setItem(
      `editor-${version}-${this.url}`,
      JSON.stringify({
        title,
        tagList,
        mainImage,
        bodyMarkdown,
        updatedAt,
      }),
    );
  };
```

which was triggering the creation of the specific item we were intending on deleting, namely, the one that held the auto-save feature draft information. 

To solve this issue, and since removing the listener was not feasible, we created an additional session storage item called `isSigningOut` that would signal when the user signing out flow would start. So by adding this logic to our `clearLocalStorageBeforeSignout` method from the `signout_confirm.html.erb` file:

```js
+ sessionStorage.setItem('isSigningOut', 'true');
```

And adding this "if-condition" in the beginning of the `localStoreContent` method of the `articleForm.jsx` component:
```js
+ if (sessionStorage.getItem('isSigningOut') === 'true') {
+    sessionStorage.removeItem('isSigningOut');
+    return;
+ }
```

We were able to successfully fix the identified bug and prevent the event listener local storage item creation.

Lastly, we updated the `userLogout.spec.js` cypress test to conform to the user logout behavior changes:
```js
expect(localStorage.length).to.eq(0);
```

# Submit the fix
A pull request was submitted and successfully merged on the Forem's project Github at https://github.com/forem/forem/pull/21776.