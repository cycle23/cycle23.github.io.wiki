Promises have a formalism in Javascript, [[Promises/A+|https://promisesaplus.com/]].

One implementation of that being demonstrated with the [[Observable Promise|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/gettingstarted/promises.md]] pattern is [[RSVP|https://github.com/tildeio/rsvp.js]].

This ends up looking very similar to the logic I use at work with the Play/Akka Actor/Future architecture in Scala for Async HTTP requests, ie:

    var getJSON = function(url) {
      var promise = new RSVP.Promise(function(resolve, reject){
        var client = new XMLHttpRequest();
        client.open("GET", url);
        client.onreadystatechange = handler;
        client.responseType = "json";
        client.setRequestHeader("Accept", "application/json");
        client.send();

        function handler() {
          if (this.readyState === this.DONE) {
            if (this.status === 200) { resolve(this.response); }
            else { reject(this); }
          }
        };
      });

      return promise;
    };

    getJSON("/posts.json").then(function(json) {
      // continue
    }, function(error) {
      // handle errors
    });

And allows the sort of async error chained behaviors used there as well:

    getJSON("/post/1.json").then(function(post) {
      return getJSON(post.commentURL);
    }).then(function(comments) {
      // proceed with access to posts and comments
    }).catch(function(error) {
      // handle errors in either of the two requests
    });

Observables can be derived from Promises or converted into Promises, essentially mapping their resolve/reject to the basic onNext and onError functions of one another. 