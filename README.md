# citizenship-data

Remote data files for the **Citizenship Test 2027** iOS app.

- `officials.json` — current officeholders used for the app's dynamic civics
  answers (President, Vice President, Speaker, Chief Justice, and each state's
  senators / governor / capital), with a `checkedDate` and `dataVersion`.
  The app ships with a bundled copy and checks this file on launch; when this
  file is newer it is validated and used instead, so answers can be corrected
  without an App Store release. All facts are public officeholder information.
