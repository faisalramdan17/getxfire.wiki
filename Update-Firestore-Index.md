There are three ways of updating Firestore security rules.

1. Creating the index on Firebase console.
2. Deploying the index from FireFluter Firebase.
3. By clicking the URL on debug console while your are developing the app. And this may be the easiest from the other two.

- Create complex indexes like below.
  - Go `Cloud Firestore => Indexes => Composite => + Create Index`

| Collection ID | Fields indexed                                                    | Query scope | Status  |
| ------------- | ----------------------------------------------------------------- | ----------- | ------- |
| posts         | category **Ascending** createdAt **Descending**                   | Collection  | Enabled |
| posts         | category **Ascending** uid **Ascending** createdAt **Descending** | Collection  | Enabled |

Example of adding Firestore indexes)
![Firestore Index](https://raw.githubusercontent.com/thruthesky/fireflutter/main/wiki/firestore-index.jpg)

- Or you can deploy Firestore index using CLI.

  - You can clone the [fireflutter firebase project](https://github.com/thruthesky/fireflutter-firebase) and deploy firestore index.
  - See [Cloud Firestore Index Definition Reference](https://firebase.google.com/docs/reference/firestore/indexes) for details.

- Or, when you develop app, you may see a warning message related in security rules. And there will be a link to generate index.
