Want to get information from **ScoreboardAPI**? Here you can find a useful list of tutorial on this plugin's API.

# Redirect to useful pages
* [pippo.it](pippo.it)


## Integration code

First of all you have to add this API to the dependencies of your plugin then you can init the **NiceBoard**.
                                         
            `  @EventHandler
    public void onjoin(PlayerJoinEvent e){

            // init NiceBoard using ScoreboardUtil
            NiceBoard nice = ScoreboardUtil.registerScoreboard(DisplaySlot.SIDEBAR, "My Title");

            // Set score of scoreboard by index
            nice.setScore("&cTest", 1);

            // Remove score of scoreboard by index
            nice.removeScore(1);

            // Set to player the NiceBoard
            nice.addPlayer(e.getPlayer());


    }`

### Updating NiceBoard
                 `int`