Personal Access Tokens are a simpler option for granting access to a private dependency.

_(Prefer a more robust and flexible solution? Check out a [different method using SSH Keypairs](https://github.com/CFC-Servers/GLuaTest/wiki/Using-an-SSH-Keypair-to-grant-access-to-private-dependencies))_

<br>

## Using GitHub Actions

There are three steps:
 - Create a Personal Access Token
 - Add your PAT to your project's Secrets
 - Update the Workflow file


### Create a Personal Access Token
On GitHub, go to your account settings:
At the bottom of the menu, go to "Developer Settings", then "Personal access tokens":

![image](https://user-images.githubusercontent.com/7936439/172762654-e71d96bc-6b10-4f2c-9ea3-ea444cf850c8.png)
![image](https://user-images.githubusercontent.com/7936439/172762675-610fa620-4c70-4619-87f4-1afeb67f1095.png)

"Generate New Token":
![image](https://user-images.githubusercontent.com/7936439/172762704-151a752d-3ab2-42fe-8b75-525a47006c89.png)

<br>

For your token's name, try to name it something that you'll remember grants GLuaTest access to your dependency.

As for the expiration date, it's _better_ if you select a definite expiration date, but it'll be _fine_ if you set it to unlimited. In our opinion, the best solution is to choose an expiration date that's 1-3 years away.

Click the "repo" checkbox to give this token access to private repositories that you have access to.
![image](https://user-images.githubusercontent.com/7936439/172763002-1219170e-4bbd-4431-b5ac-472e041154da.png)

Then, generate the token.

Once it's generated, be sure to copy the token (you can only see it once!).

### Add your PAT to **Your Project**'s Secrets

Go to **Your Project**s repository settings, then navigate to Secrets -> Actions:

![image](https://user-images.githubusercontent.com/7936439/172763198-2358a54a-ca65-4a51-94ec-61117d6e9c9b.png)


New repository secret:

![image](https://user-images.githubusercontent.com/7936439/172763235-cfd3ce6a-94f7-4cfa-9772-a223fd595d98.png)


Be sure to name it something that reminds you it's for GLuaTest. Paste your Personal Access Token into the `Value` input, then click "Add secret"

![image](https://user-images.githubusercontent.com/7936439/172763391-0db2cbf5-1c68-47a7-b1ef-53d2c07782ff.png)


### Update the Workflow
You need to share your Personal Access Token with GLuaTest.

Add the `github-token:` key to the `with` block of your GLuaTest step:
```yml
name: GLuaTest Runner

on:
  pull_request:

jobs:
  run-tests:
    uses: CFC-Servers/GLuaTest/.github/workflows/run_tests.yml@main
    with:
        github-token: "${{ secrets.GLUATEST_TOKEN }}"
```

All done! When GLuaTest runs, it will be able to clone your project's private dependencies.

