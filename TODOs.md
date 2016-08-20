List of TODO in the Music Graph Explorer project, in no order of priority:

2. Compute Artist relevance within a Genre.

3. Add `Artist` relevance within a `Genre` in the `DataAccess.GetArtistForSpotifyId` method. This can only be done once we compute Artist relevance within a genre.

4. Add `Artist` relevance within a `Genre` in the `DataAccess.GetAllArtistsForGenres` method. This can only be done once we compute Artist relevance within a genre.

5. Figure out a way to speed up computation of relevance scores between artists and between artist and genre. Think of parallelizing the process.

6. Find a way to implement full text search to search artists and genres by name

7. add settings to tests

8. read the list of seed artists from a settings file