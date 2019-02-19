## Native Code
- Written in Objective-C (iOS) or Java (Android)
- React Native takes your JavaScript and uses that logic to interact with the native code
## JavaScript code
- Use different APIs (core React Native or a third party package) to interact with the underlying native implementations
## How to Update
- Send out a new JavaScript bundle, once the user downloads it they have the updated logic
  -  When modifying JavaScript or image assets information bundled and ship out over the air because all of the underlying APIs are the same as they were before
- To update via the app store use the regular tools (either iTunes Connect or Google Play Developer Console) to upload a new .ipa or .apk
  - When ypu upgrade React Native you’re modifying the native project; or whenever you add a third party package and have to run react-native link
## Tools
- CodePush is a tool developed by Microsoft to quickly and easily manage and update your production React Native JavaScript bundles
- Fastlane helps automate many of the repetitive tasks that come along with building the native app
- Bitrise/CircleCI allow you to automate the build & deployment process of your native app