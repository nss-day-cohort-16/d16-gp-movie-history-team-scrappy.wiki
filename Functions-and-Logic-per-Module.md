## Controller
1. CreateListeners
1. Call search(input);
1. call showUntracked() on toggle
1. call showTracked() on toggle
1. call showWatched() on toggle
1. call showFavorites() on toggle


## Model
1. Check if someone is logged in (calls loadPage with argument yes or no)
1. search(input) This function calls Firebase(input)and OpenMove(input), call compare(), displaySearchResults(results)
1. compare(result1, result2) returns 1 json file of unique moveies
1. showUntracked() run compare and return only results that do not have firebase uid
1. showUnwatched() will call getWatched(false)
1. showWatched() will call getWatched(true)
1. showFavorites(), then call
1. AddMovie

## View
1. loadPage(loggedIn) takes yes or no. show sectoin-home OR section-unwatched
1. displaySearchResults(results) use 1 object will have keys of watched or unwatched, etc. hide other pages, show results in movie section, untoggle toggles.
1. renderMovies(object, state)

## Open Movie Interactions
1. getMovies(string) is an ?s search with a string
1. getFullMovie(imdbID)

## FireBase Interactions
1. getWatched(boolean) returns json object with either all watched=true or watched=false
1. searchFirebase(title)
1. getFavorites() returns json object with rating = 10

