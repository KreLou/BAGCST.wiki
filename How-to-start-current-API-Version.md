# Requirements
- .Net Core framework

# Steps
1. Checkout the branch `master_api`
2. Open the repository in the file-explorer. (GitHub Desktop click `STRG + SHIFT + F`
3. Copy the folder `api` to your desktop
4. Open command promt, navigate into the folder `BAGCST/api/api`
5. Open the file `Program.cs` an be sure, the following code-block is setted: 
```c#
WebHost.CreateDefaultBuilder(args)
                .UseUrls("http://localhost:5000")
                .UseStartup<Startup>();
```
Hint: You can replace localhost with you local-ip. But then you have to change it on step 7 also.
6. Save the file and start the server: `dotnet run`

### How to connect to the api
7. Open the file `environment.ts` and set the apiURL to:
```ts
export const environment = {
  production: false,
  apiURL: 'http://localhost:5000'
};
```
8. In the loader-services use: 'environment.apiURL'