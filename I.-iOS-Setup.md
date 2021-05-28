What to do: Create iOS app in Firebase and add the GoogleService-Info.plist into Flutter project.

- Click `iOS` icon on `Project Overview` page to add `iOS` app to Firebase.
- Enter iOS Bundle ID. Ex) com.fireflutter.app
  - From now on, we assume that your iOS Bundle ID is `com.fireflutter.app`.
- click `Register app`.
- click `Download GoogleService-Info.plist`
  - And save it under `[flutter_project]/ios/Runner` folder.
- click `Next`.
- click `Next` again.
- click `Next` again.
- click `Continue to console`.

- open `[flutter_project]/ios/Runner.xcworkspace` with Xcode.
- click `Runner` on the top of left pane.
- click `Runner` on TARGETS.
- edit `Bundle Identifier` to `com.fireflutter.app`.
- set `iOS 11.0` under Deployment Info.
- Darg `[flutter_project]/ios/Runner/GoogleService-Info.plist` file under `Runner/Runner` on left pane of Xcode.
- Close Xcode.

- You may want to test if the settings are alright.
  - Open VSCode and do [FireFlutter Initialization](#fireflutter-initialization) do some registration code. see [User Registration](#user-email-and-password-registration) for more details.
