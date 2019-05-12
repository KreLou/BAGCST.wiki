# Requirements
- .Net Core framework

# Steps
1. Check out the branch `master_api`
2. Open the repository in the file-explorer. (GitHub Desktop press `STRG + SHIFT + F`)
3. Copy the folder `api` to your desktop
4. Open command prompt, navigate into the folder `BAGCST/api/api`
5. Open the file `Program.cs` and be sure, the following code-block is set: 
```c#
WebHost.CreateDefaultBuilder(args)
                .UseUrls("http://localhost:5000")
                .UseStartup<Startup>();
```
Hint: You can replace localhost with you local IP-Address. If you do this, you have to change it in step 7 too.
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