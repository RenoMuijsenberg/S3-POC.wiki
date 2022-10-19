This POC is based on the [login with Google POC for Angular](https://github.com/RenoMuijsenberg/S3-POC/wiki/POC-Google-login-Angular).

## Google cloud console
* Navigate to [google development console](https://console.cloud.google.com/)
* Select project you want to use and go to dashboard of this project
* In the menu select API's and services > Enable API's and services.
* Click + Enable API's and services in the top bar.
* Search for google calendar api.
* Enable it for your project.

## Code part
* First we need to request permission for using the google calendar api from the user.
* In the app.module.ts we specify the scope we want to request.
* Make a variable like this:
```ts
const googleLoginOptions: GoogleInitOptions = {
    scopes: 'https://www.googleapis.com/auth/calendar.events'
};
```
* Add the variable after where you pasted the client id in the providers section.
* Go to the app.component.ts and add the following code to request an access token:
```ts
getAccessToken(): void {
  this.authService.getAccessToken(GoogleLoginProvider.PROVIDER_ID).then(accessToken => {
    this.accessToken = accessToken
    
  }).then(() => {
    this.addEventToCalendar();
  });
}
```
* Add a variable: `private accessToken = "";`
* Update the subscribe for login to use callbacks: 
```ts    
this.authService.authState.subscribe({
  next: user => {
    this.user = user;
    this.getAccessToken();
  },
  error: err => console.log(err),
  complete: () => this.addEventToCalendar()
});
```
* Now we need to create the addEventToCalendar function:
```ts
addEventToCalendar(): void {
  if (!this.accessToken) return;
  
  const headers = {Authorization: `Bearer ${this.accessToken}`}
  const body = {
    "end": {
      "dateTime": "2022-10-20T15:30:00",
      "timeZone": "Europe/Amsterdam"
    },
    "start": {
      "dateTime": "2022-10-20T15:00:00",
      "timeZone": "Europe/Amsterdam"
    },
    "summary": "Rebellion",
    "description": "Test lalalala"
  };
  
  this.httpClient.post('https://www.googleapis.com/calendar/v3/calendars/primary/events', body,{headers}).subscribe({
    next: () => alert("Successfully added to calendar"),
    error: err => console.log(err)
  });
}
```
* Add the httpClient to the constructor:
```ts
  constructor(private authService: SocialAuthService, private httpClient: HttpClient) { }
```
* That is it you will now have a functioning google calendar API
## Result:
![image](https://user-images.githubusercontent.com/43666923/196651528-78576ce2-78d3-4c5b-a01a-d55d7e4eab4e.png)
