## The Issue

The [issue](https://github.com/forem/forem/issues/21753) was reported by @kaustubh-tripathi-1, who identified a bug where the sign-out confirmation modal ("Are you sure you want to sign out?") would reappear immediately after a user signs out and logs back in. This created a confusing and repetitive user experience.

## Requirements

As a user, once I confirm sign-out and subsequently log back into the platform, I want to be redirected to a meaningful page (like the homepage or previously visited content), without seeing the sign-out modal again.

## Design to the Fix

The issue was caused by the application storing the "/signout_confirm" path before sign-out and reusing it after logging back in. This led to the modal rendering again post-login.

To solve this, the `after_sign_in_path_for` method in` ApplicationController` was updated to check whether the stored location is "/signout_confirm". If so, the method overrides the path and redirects the user to the homepage (`root_path`) with a `signin=true` parameter, ensuring a clean login experience.

This solution restores the intended UX by breaking the unintended loop between sign-out and sign-in.

![issue](https://github.com/user-attachments/assets/903b5678-f2e6-4c7f-a47e-bdcf8ff56c91)

## Source code files

The source files modified on this issue were:
- app/controllers/application_controller.rb
- spec/requests/sessions_spec.rb

## Fix source code

The following logic was added to `after_sign_in_path_for` to handle the edge case:

```ruby
def after_sign_in_path_for(resource)
    if current_user.saw_onboarding
        path = request.env["omniauth.origin"] || stored_location_for(resource) || root_path(signin: "true")
+
+       if URI.parse(path).path == "/signout_confirm"
+           path = root_path(signin: "true")
+       end
+
        signin_param = { "signin" => "true" } # the "signin" param is used by the service worker

        uri = Addressable::URI.parse(path)
```

To ensure that the bug is resolved and doesn't reappear, a test was written:

```ruby
+    it "redirects to root path if stored location is /signout_confirm" do
+        allow_any_instance_of(ApplicationController).to receive(:stored_location_for).and_return("/signout_confirm")
+
+        post user_session_path, params: {
+            user: {
+                email: user.email,
+                password: user.password
+            }
+        }
+
+        # Devise normally redirects to a default or configured path on success.
+        expect(response).to have_http_status(:found)
+        # Check that the user is redirected to the root path.
+        expect(response).to redirect_to(root_path(signin: 'true'))
+        # Reload from DB to observe changes from user.update_tracked_fields!(request).
+        user.reload
+        expect(user.current_sign_in_at).not_to be_nil
+        expect(user.current_sign_in_ip).not_to be_nil
+    end
```

## Submit the fix
A pull request was submitted and successfully merged on the Forem's project Github at https://github.com/forem/forem/pull/21763.