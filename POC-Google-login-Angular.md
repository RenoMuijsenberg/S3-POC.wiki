## What do we need in this project:
* Login component

## Google cloud console steps:
* First go to [google development console](https://console.cloud.google.com/).
* Create a new project.
* After you created a new project select the project for use.
* Select in the menu bar API and services > OAuth consent screen.
* Fill in the details for using external users.
* After go to credentials in the menu and create new oAuth2 credentials.
* Add local host to the authorize javascript origins and redirect uri's.
* Create and copy client id in from pop up window.

##
* Start a new project in the desired folder with ng new {project name}
* Install social logins package with npm i @abacritt/angularx-social-login
* In the app.module.ts add `SocialLoginModule` to the import section
* Add the following code to the providers section:
`    {
      provide: 'SocialAuthServiceConfig',
      useValue: {
        autoLogin: false,
        providers: [
          {
            id: GoogleLoginProvider.PROVIDER_ID,
            provider: new GoogleLoginProvider(
              'clientId'
            )
          }
        ],
        onError: (err) => {
          console.error(err);
        }
      } as SocialAuthServiceConfig,
    }`

* And replace `clientId` with the copied client id.
* After place the following code in the component.
`  user: any;`
  `loggedIn: any;`

  `constructor(private authService: SocialAuthService) { }`

  `ngOnInit() {`
    `this.authService.authState.subscribe((user) => {`
      `this.user = user;`
      `this.loggedIn = (user != null);`
      `console.log(this.user)`
    `});`
  `}`
* After this code add the button to the html: `<asl-google-signin-button type='standard' size='medium' theme="filled_black"></asl-google-signin-button>`
* And that is it you will now have a fully functioning login with google.

![image](https://user-images.githubusercontent.com/43666923/196383060-aeb78ab0-d122-4805-8575-c0619593c3d9.png)
