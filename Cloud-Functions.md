## Writing functions

In order to keep a maintainable `index.js` the project declares functions in separate files which are then dynamically named and referenced from the index.

### Conventions

- Should follow a directory structure based on the Firebase service
- Should be named based on the event type
- Must use a `.f.js` suffix in the filename
- Should store tests with the function

```
functions/
  auth/
    on_create.f.js
    on_delete.f.js
  firestore/
    users/
      on_create.f.js
    content/
      on_write.f.js
  utils/
    helper.js
```

This will result in the following functions being deployed

```
authOnCreate
authOnDelete
firestoreUsersOnCreate
firestoreContentOnWrite
```

[> More on organising Cloud Functions](https://codeburst.io/organizing-your-firebase-cloud-functions-67dc17b3b0da)

## Testing functions

### Linting and format

Coding standards are defined in `.eslintrc.json` and `.prettierrc`.

```bash
$ npm run lint
$ npm run prettier
```

### Unit

Tests are written using [Jest](https://jestjs.io/) and include a coverage report. As a soft rule we aim for 80% coverage. Exported modules must include tests.

```bash
$ npm test
```

### Integration

Integration tests can be run in two different modes, Online and Emulated. Online tests will execute and use the associated Firebase project, reading and writing content to Firestore etc. In emulated mode, these requests are captured and executed against the appropriate emulator i.e. you can write and assert content has been saved to the emulated Firestore without mocking.

```bash
$ npm run test:spec
$ firebase emulators:exec 'npm run test:spec'
```

Integration tests require a config to be defined along with a service account key stored in `/.credentials/.service-account-key.json`. You can download a service account key from Firebase - this should never be uploaded to git.

### Conventions

- Should include tests in same directory as the module
- Should follow a `describe('My Module')` ... `it('should ...')` format
- Must use `.unit.test.js` suffix for unit tests
- Must use `spec.js` suffix for integration tests

```
functions/
  firestore/
    content/
      on_write.f.js
      on_write.unit.test.js
      on_write.spec.js
```

Test configuration is managed in the `jest.config.js`.

### Running functions locally

You can run your functions locally before commiting them into CI. This executes your functions against your currently set Firebase project. Use `firebase list` and `firebase set` commands to manage which project to target.

```bash
$ npm run shell
```

The console will list out the available functions which can then be run by providing some json data and any params

```
firestoreContentOnWrite({ before: oldData, after: newData, params: { id: 123 } })
```

[> More details for running locally](https://firebase.google.com/docs/functions/local-emulator)

## Configuration

### Variables

`farmsmart.sheets.api.key` - project config that holds the sheets api key used to access a google spreadsheet from the cloud function

`farmsmart.scorematrix.doc.id` - the google spreadsheet document id to the score matrix data

```bash
# add configs
$ firebase functions:config:set farmsmart.sheets.api.key="<gcp_api_key_for_spreadsheets>" farmsmart.scorematrix.doc.id="<google_spreadsheet_doc_id>"

# retrieve all cloud function configs set for the current project
$ firebase functions:config:get
```
