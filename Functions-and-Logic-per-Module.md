## Controller
1. CreateListeners
1. Call search(input);
1. call showUntracked() on toggle
1. call showTracked() on toggle
1. call showWatched() on toggle
1. call showFavorites() on toggle


## Model
1. Check if someone is logged in (calls loadPage with argument yes or no)
1. search(input) This function calls Firebase(input)and OpenMove(input), call compare(), renderMovies(object, search)
1. compare(result1, result2) returns 1 json file of unique moveies
1. showUntracked() run compare and return only results that do not have firebase uid, then call renderMovies(object, untracked)
1. showUnwatched() will call getWatched(false), then call renderMovies(object, unwatched)
1. showWatched() will call getWatched(true), then call renderMovies(object, watched)
1. showFavorites(), then call renderMovies(object, favorites)
1. AddMovie(movieId) will call trackMovie(), 
1. DeleteMovie(movieId) will call hideMovie(), 
1. UpdateRating(movieId) will call changeRating(), 
1. addToWatchList(movieId) will call changeRating(), 

## View
1. loadPage(loggedIn) takes yes or no. show sectoin-home OR section-unwatched
1. renderMovies(object, state) state switches = favorites, watched, unwatched, untracked, search (hide correct toggles, display correct container, push results)
1. renderCard(object) have logic to know how to display it, tracked or not
1. hideMovie(movieID)
1. changeRating(movieID)
1. trackMovie(movieID)

## Open Movie Interactions
1. getMovies(string) is an ?s search with a string
1. getFullMovie(imdbID)

## FireBase Interactions
1. getWatched(boolean) returns json object with either all watched=true or watched=false
1. searchFirebase(title)
1. getFavorites() returns json object with rating = 10

