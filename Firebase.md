# FireStore Database:
FireStore uses documents and collections to store data. 
* A collection is similar to a table and contains one or more documents.
* A document is similar to a row in a table and contains one or more fields.
* A field is similar to an attribute of a table, but are not static for all documents.
* Two documents in the same collection can contain different fields and even a different number of fields.
* Each post in the cloud firestore has an array of comments and likes that stores the user's uid based on the number of users that liked and commented on that post.

# Reading from FireStore
Reading data from all documents requires a stream to continually update the data as it changes in FireStore.
```
Widget readData(BuildContext context, String id, String tableName) {
    return StreamBuilder(
      stream: FirebaseFirestore.instance.collection(tableName).snapshots(),
      builder: (BuildContext context, AsyncSnapshot<QuerySnapshot> snapshot) {
        if (!snapshot.hasData) {
          return const Center(
            child: CircularProgressIndicator(),
          );
        }

        return ListView(
          children: snapshot.data!.docs.map((document) {
            return Container(
              child: Center(child: Text(document['username'])),
            );
          }).toList(),
        );
      },
    );
  }
```