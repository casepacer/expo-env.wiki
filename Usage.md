Sample config.json:
```
{
  "expo": {
    "name": "CasePacer PDA",
    "slug": "CasePacerIntake",
    "sdkVersion": "34.0.0",
    "platforms": [
      "ios",
      "android"
    ],
    "orientation": "portrait",
    "icon": "./assets/images/default.png",
    "ios": {
      "config": {
        "branch": {
          "apiKey": "generic_key"
        }
      }
    },
    "android": {
      "package": "com.casepacer.mobileintake",
      "config": {
        "branch": {
          "apiKey": "generic_key"
        }
      }
    },
    "version": "1.0.29"
  }
}
```

Sample development.config.js:
```
const config = {
  "expo": {
    "name": "Super Law Firm",
    "icon": "./assets/images/superLF.png",
    "ios": {
      "config": {
        "branch": {
          "apiKey": "superLF-key"
        },
      },
    },
    "android": {
      "package": "com.casepacer.mobileintake-super",
      "config": {
        "branch": {
          "apiKey": "superLF-key"
        }
      },
    },
  },
  extra: {
    API_BASE_URL: 'https://intake.casepacer.com/RestClientMobile/'
  }
};
// export a promise if async operation is required (e.g. ajax/fetch call)
module.exports = Promise.resolve(config);
```

Sample cli command:
```
npx expo-env --env=development
```
(`npx` isn't needed when run from inside `npm run` script)

Sample output:
```
{
  "expo": {
    "name": "Super Law Firm",
    "slug": "CasePacerIntake",
    "sdkVersion": "34.0.0",
    "platforms": [
      "ios",
      "android"
    ],
    "orientation": "portrait",
    "icon": "./assets/images/superLF.png",
    "ios": {
      "config": {
        "branch": {
          "apiKey": "superLF-key"
        }
      }
    },
    "android": {
      "package": "com.casepacer.mobileintake-super",
      "config": {
        "branch": {
          "apiKey": "superLF-key"
        }
      }
    },
    "version": "1.0.29"
  },
  "extra": {
    "API_BASE_URL": "https://intake.casepacer.com/RestClientMobile/"
  }
}
```