#### How to manage state

[state_manage](https://book.flutterchina.club/chapter3/state_manage.html)


#### riverpod

If want the other widget rebuild after the provider state changed. Then the provider watch must contains state. if not, the other widget will not rebuild.
Consumer(
        builder: (context, watch, child) {
            final userAuth = watch(userAuthProvider.state);
        }
)

[consumer widget not rebuild](https://stackoverflow.com/questions/65761240/consumer-not-rebuilding-ui-using-riverpod)

