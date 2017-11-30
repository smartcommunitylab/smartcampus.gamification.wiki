The `game-engine.test` module provides an environment to define and test own game rules using JUnit.

It's possible to test game rules ovveriding the abstract class `GameTest` and defining the its unimplemented methods.
The methods to implement are:
* initEnv(): with this method it's possible to define a particular game scenario (such as a set of player states). This can be useful to test an aspect of a rule and its impact on game flow. Implemented the method empty to have a clean situation.
* defineGame(): method to define the game.
* defineExecData(List<ExecData> execList): use this method to simulate engine execution.
    To do this add `ExecData` elements to execList.
    ExecData strutcture
```
protected class ExecData {
	private String gameId;
	private String actionId;
	private String playerId;
	private Map<String, Object> data;
```
* analyzeResult(): use this method to analyze environment resulting from the game execution.

`GameTest` provides some helper methods:
* `public void defineGameHelper(String gameId, List<String> actions,
			List<GameConcept> concepts)` : useful to define the game.
* `public void loadClasspathRules(String gameId, List<String> rulesPath)`: load rules from classpath.
* `public void loadFilesystemRules(String gameId, List<String> rulesPath)`: load rules from file system.
* `public void addGameTask(String gameId, GameTask gt)`: add game task to game.
* `public void assertionPoint(String gameId, Double score, String playerId,
			String conceptName)`: assert a point in `analyzeResult`
* `public void assertionBadge(String gameId, List<String> values,
			String playerId, String conceptName)`: assert a badge in `analyzeResult`

`PointConceptStateHelper` provides some utility methods to create instances of PointConcept in a specific state (i.e. to put some score in the past period instances). Use it in `initEnv()` to setup specific player state scenario.
The helper is provided by `PointConceptStateHelperFactory`.

Snipper of use

```
 public void initEnv() {
        Date moment = Date.from(
                LocalDate.now().minusDays(5).atStartOfDay(ZoneId.systemDefault()).toInstant());

        PointConceptStateHelper h =
                helperFactory.instanceOf(GAME, "green leaves").setScoreInTime(moment, 5d);
        moment = Date.from(
                LocalDate.now().minusDays(3).atStartOfDay(ZoneId.systemDefault()).toInstant());
        h.setScoreInTime(moment, 12d);
        moment = Date.from(LocalDate.now().atStartOfDay(ZoneId.systemDefault()).toInstant());
        h.setScoreInTime(moment, 13d);
        savePlayerState(GAME, "gambit", Arrays.asList(h.build()));


    }
```


Module provides a game test sample, `GreenGameTest`. It is a good reference point for details.
