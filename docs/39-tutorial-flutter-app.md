# 39. Tutorial: a Flutter app that shows your content

About twenty minutes. You will run a gateway, make a read-only token, and build a Flutter app that lists, counts and pages through records. Then you will try editing and live changes with the example app.

You need Flutter 3.x (Dart 3 or newer) and a gateway. The Dart package is `sethucms` on pub.dev. It works on Android, iOS, web and desktop.

## 1. Run the gateway and connect a database

Do steps 1 to 3 of doc 36 (run the gateway, connect a database, make a token). For this tutorial the memory adapter with its demo content is enough.

## 2. Make a token for the app

Create a **Viewer** token (**Roles and access, API tokens**) and copy it. A Viewer can read published content and nothing else.

Be careful: **anything inside an app can be read by the people who install it.** A token in your app is not a secret. So:

- Put only a Viewer token in an app, and expose only collections that are meant to be public.
- Never put an admin or editor token in an app.
- For content that belongs to one signed-in person, have your own backend sign the person in and give the app a short-lived token. `SethuClient` accepts a function for the token, so it can fetch a fresh one each time.

## 3. Add the package

```sh
flutter create my_app
cd my_app
dart pub add sethucms
```

## 4. List records

Replace `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:sethucms/sethucms.dart' hide contains;

// Android emulator: use http://10.0.2.2:8080 and pass allowInsecureHttp: true.
final cms = SethuClient('http://127.0.0.1:8080', token: () => 'YOUR_VIEWER_TOKEN');

void main() => runApp(const MaterialApp(home: Articles()));

class Articles extends StatefulWidget {
  const Articles({super.key});
  @override
  State<Articles> createState() => _ArticlesState();
}

class _ArticlesState extends State<Articles> {
  late final Future<ListResult> _page = cms
      .collection('YOUR_CONNECTION_ID', 'articles')
      .orderBy('id', descending: true)
      .limit(20)
      .list();

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: const Text('Articles')),
        body: FutureBuilder<ListResult>(
          future: _page,
          builder: (context, snapshot) {
            if (snapshot.hasError) {
              return Center(child: Text('${snapshot.error}'));
            }
            final page = snapshot.data;
            if (page == null) {
              return const Center(child: CircularProgressIndicator());
            }
            return ListView(
              children: [
                for (final row in page.data)
                  ListTile(title: Text('${row['title'] ?? row['id']}')),
              ],
            );
          },
        ),
      );
}
```

Find your connection id in the admin app, under **Connections**. Run it with `flutter run -d linux` (or any device). Change a title in the admin, press **Publish**, and restart the app: the list changes.

Errors arrive as `SethuApiError` with a `code` (for example `UNAUTHORIZED`) and a plain message. Database error text never reaches the app.

## 5. Filter, sort and page

```dart
final orders = cms.collection('YOUR_CONNECTION_ID', 'orders');

final page = await orders
    .where(eq('status', 'paid'))
    .where(gt('total', 100))
    .orderBy('created_at', descending: true)
    .limit(20)
    .list();

// Next page:
final more = await orders.where(eq('status', 'paid')).limit(20).after(page.nextCursor).list();

// Every match, page after page:
await for (final order in orders.where(eq('status', 'paid')).iterate()) {
  print(order);
}
```

## 6. Count records (SDK 0.2.0 and newer)

```dart
final paid = await orders.where(eq('status', 'paid')).count();
print('${paid.exact ? '' : 'at least '}${paid.count} paid orders');
```

Counting stops at a cap (1000 by default) so a huge table answers fast. `exact` is false when it stopped at the cap.

## 7. Write, drafts and changes (SDK 0.2.0 and newer)

These need a token with the **Editor** role, which does not belong in a shipped app. Use them from an app that only your team uses, or from a backend. The example app shows them working.

```dart
await orders.create({'status': 'new'});

// An edit that is not in the database until you publish it:
final draft = await orders.drafts.create(recordId: 7, values: {'status': 'paid'});
await orders.drafts.schedule(draft.id, DateTime.utc(2027, 1, 1, 9)); // publish later
// or now: await orders.drafts.publish(draft.id, version: draft.version);

// Changes made through the gateway, as they happen (checked every 2 seconds):
await for (final change in cms.changes()) {
  print('${change.seq} ${change.event}');
}
```

The change stream shows only changes made through the gateway, not changes made directly in your database. If it reports a gap (`onGap`), some older events were removed: read your data again in full.

## 8. Try the example app

The `sethucms-examples` repository has a ready Flutter app with a connect screen, record list, add, edit, delete, counts and a live changes box:

```sh
cd sethucms-examples/flutter
flutter pub get
flutter run -d linux
```

See its README for the browser and Android steps. For the browser, start the gateway with `SETHUCMS_ALLOWED_ORIGINS` set to the app's address, as for any website (doc 34).

## What next

- Doc 25: use SethuCMS from your app.
- Doc 31: files and images (the Dart SDK can upload with `cms.files(connectionId).upload(...)` in 0.2.0 and newer).
- Doc 13: how drafts work.

**Status:** version 0.2.0 of the Dart package is not on pub.dev yet. Until it is, sections 6 and 7 need the package from the `sethucms-sdk-dart` folder. The example and these snippets have been checked with the analyzer and tests, not against a live gateway.
