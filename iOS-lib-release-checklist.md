1. make sure iOS6 SDK is installed (linked under /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/)
2. Make sure your branch is up to date with master
3. Run the "pod spec lint" command in the Mixpanel.podspec folder and verify that the file is validated.
4. Run HelloMixpanelTests in a combination of these scenarios.
   - Base SDKs: 6, 7
   - Deployment Targets: 6, 7
   - Simulators: 3.5inch, 4inch, iPad
   - Devices: iPhone4S, iPhone5, iPhone 5S
   - Simulator OS: 6, 7
5. As well as unit tests, do a basic sanity test on a phone where you look at
   the output log and make sure events are getting queued/flushed, check
   backgrounding / killing the app, make sure events and properties don't get
   lost.
6. Once you are satisfied the code is good, merge into master.
7. Update the #define VERSION in Mixpanel.m, and change the version number in Mixpanel.podspec
8. Create a tag for the new version. Format is "v1.2.3" and push it.
9. Go to github releases page and create a new release, with the best, most user-friendly explanation you can muster.
10. Release it.
11. Fork https://github.com/CocoaPods/Specs and add a new folder under `Mixpanel` for the new version. Copy the new Mixpanel.podspec form step 6 in there, and submit a pull request.
12. Talk to Marshall about what you just released. He will send out an email to the dev mailing list.