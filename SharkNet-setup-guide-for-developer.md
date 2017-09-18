## Setting Up SharkNet

  - [ ] Checkout the [SharkFW][2] project (NOT SharkNet!)
  - [ ] Install maven integration if you don’t use IntelliJ (which supports maven natively)
  - [ ] After the checkout, run mvn clean install, this will install SharkFW to the local maven repository
  - [ ] Checkout the SharkNet project [Android Studio]
  - [ ] Open a command prompt and navigate to the in step 4 ceated folder of SharkNet
  - [ ] Type and execute the following command: git submodule update --init --recursive –remote
  - [ ] Within the SharKNet project, execute the Gradle command: installDebug
  - [ ] You should now be able to run the project (Run ‘app‘)



[1]: https://github.com/SharedKnowledge/SharkNet-Api-Android
[2]: https://github.com/SharedKnowledge/SharkFW
[3]: https://github.com/SharedKnowledge/SharkNet
[4]: http://sharedknowledge.github.io/#sharknet
[5]: https://developer.android.com/studio/run/device.html