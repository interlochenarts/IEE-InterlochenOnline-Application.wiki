# Running the Angular UI

## IEE Interlochen Online/Angular1
### Build the UI
#### Follow the directions in the "README" file to build and compress the Angular UI
* `ng build --configuration production --aot --output-hashing=none` runs the build
* `./compressBuild.sh` compresses the build
* The compressed UI is printed here: `/Users/'you'/IdeaProjects/IEE-InterlochenOnline-Application/Salesforce/src/staticresources/IEE_IO_Application_Angular.resource`

### Run the UI
* Login to salesforce
* Go to Setup > Static Resources
* Find the specific UI (ex: IEE_IO_Application_Angular) and click into the link
* Select "Edit" and then "Choose File" and select the `.resource` file above.
* Save

## SalesForce/Angular2
### Build and Compress the UI
* `npm run build`
* Then when that finishes, you should be able to right-click on the `AC_Form.resource` in the `Project` tab of the IDE
* go down to `Illuminated Cloud` then choose the Force Save option