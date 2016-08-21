List of TODO in the Music Graph Explorer project, in no order of priority:

2. Compute Artist relevance within a Genre.

3. Add `Artist` relevance within a `Genre` in the `DataAccess.GetArtistForSpotifyId` method. This can only be done once we compute Artist relevance within a genre.

4. Add `Artist` relevance within a `Genre` in the `DataAccess.GetAllArtistsForGenres` method. This can only be done once we compute Artist relevance within a genre.

5. Make `DataAccess` multi-threaded. This means processing results in a multi-threaded fashion. This will require using `Parallel.Foreach` ([msdn article](https://msdn.microsoft.com/en-us/library/dd460720(v=vs.110).aspx)). This will also require making `IStatementResult` of neo4j driver thread safe using a `ConcurrentBag`.

6. Make GraphStore.Write multi-threaded for multi-threaded writes. This may require to make Artist and Genres thread safe and use `ConcurrentBag` instead of list. In order to do parallel writes, we will need to use multiple instances of dal. Have to decide whether the right architecture is to spin multiple instances of the GraphStore.Write application working of a single queue.

6. Find a way to implement full text search to search artists and genres by name

7. add settings to tests

8. read the list of seed artists from a settings file