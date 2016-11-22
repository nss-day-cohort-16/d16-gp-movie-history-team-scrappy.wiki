## Controller
1. CreateListeners
1. Call search(input);
1. call showUntracked() on toggle
1. call showTracked() on toggle
1. call showWatched() on toggle
1. call showFavorites() on toggle
1. listen to stars (nate will let you know how to do that once he renders stars). call Model.UpdateRating(movieId, rating)

## Model
1. Check if someone is logged in (calls loadPage with argument yes or no)
1. search(input): use getUser() then call Firebase.searchFirebase(input) if applicable and OpenMovies.getMovies(input), save input, and call signIn something, then call compare(), renderMovies(object, search)
1. compare(result1, result2) returns 1 json file of unique moveies
1. showUntracked() run compare and return only results that do not have firebase uid, then call renderMovies(object, untracked)
1. showUnwatched() will call getWatched(false), then call renderMovies(object, unwatched)
1. showWatched() will call getWatched(true), then call renderMovies(object, watched)
1. showFavorites(), then call renderMovies(object, favorites)
1. AddMovie(movieId) will call getFullMovie(imdbID), call Firebase.addMovie(object), call renderCard(object)
1. DeleteMovie(movieId) will call hideMovie(), 
1. UpdateRating(movieId, rating) will change object then call renderCard(object) with new object
1. addToWatchList(movieId) push new object to firebase will call renderCard(object),
1. Call getUser() on page load, then call LoadPage(loggedIn).

## View
1. loadPage(loggedIn) takes yes or no. show sectoin-home OR section-unwatched
1. renderMovies(object, state) state switches = favorites, watched, unwatched, untracked, search (hide correct toggles, display correct container, push results)
1. renderCard(object) have logic to know how to display it, tracked or not. check for stars
1. hideMovie(movieID)

## Open Movie Interactions
1. getMovies(string) is an ?s search with a string
1. getFullMovie(imdbID)

## FireBase Interactions
1. getWatched(boolean) returns json object with either all watched=true or watched=false
1. searchFirebase(title)
1. getFavorites() returns json object with rating = 10
1. addMovie(object)
1. removeMovie(object)
1. updateRating(object)
1. sign in/sign out/sign up shit
1. getUser() returns true or false