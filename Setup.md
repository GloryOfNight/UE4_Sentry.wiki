
#### Step 1
To clone this plugin you must enter your project directory, open your CMD or Git Bash terminal. After that use command below to clone plugin:
```
https://github.com/GloryOfNight/UE4_Sentry.git Plugins/Sentry
```

#### Step 2
Regenerate and open your .uproject file. Make sure press Yes on code recompile, otherwise magic will not work

#### Step 3
Go to: Edit -> Plugin -> Analytics -> Make sure Sentry is enabled

After that:
Go to: Edit -> Project Settings -> Plugins (category) -> Sentry

Now you need to set your DSN, you can copy it from [sentry.io](https://sentry.io/):
On Website -> Sentry Project -> Settings icon (on the right top) -> Client Keys (DSN) -> Copy DSN Key (first, at the top)

Next: [Setup CPP](https://github.com/GloryOfNight/UE4_Sentry/wiki/Cpp-API-Prerequisites)

Go back to Unreal and paste DSN key into DSN setting. 

On top right of project settings -> Set as Default -> Yes

Done! Now Sentry plugin configured with your Sentry project.

Next: [Setup CPP](https://github.com/GloryOfNight/UE4_Sentry/wiki/Cpp-API-Prerequisites)