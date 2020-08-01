# How to create an UHCLebrel expansion
For creating an expansion for this plugin, you will need Java knowdelge and Spigot/Bukkit knowdelge.
This plugin implements 3 events: EstadoChangeEvent, fired each time the game status changes, EpisodioChangeEvent, fired each time a part of the game ends and the next one starts, and SecondEvent, which is not related to UHC as it fires each 20 ticks (1 second).
Also you will be able to access all the current game data (players, teams status, etc)
With those events, you should be able to create an expansion.
You can easily add the plugin to your plugin using Maven:
```xml
<dependency>
  <groupId>ga.palomox.plugins</groupId>
  <artifactId>uhclebrel</artifactId>
  <version>mcversion-SNAPSHOT</version>
</dependency>
```
where mcversion is your minecraft version, starting with 1.16.1. And this to your repositories part
```xml
<repository>
  <id>palomox-repo</id>
  <url>https://repo.palomox.ga/maven-public</url>
</repository>
```
## Example Expansion
Let's supose you want to create an expansion that sends a title to all the participants when the status changes to finished:
```java
public class sendTitle implements Listener{
	@EventHandler
	public void onGameFinished(EstadoChangeEvent e) {
		if(e.getNuevoestado() == EstadosJuego.FINALIZADO) {
			for(Mamerto tmp : UHCLebrel.instance.getJuego().getParticipantes()) {
				tmp.getPlayer().sendTitle("Game has ended", null, 10, 50, 10);
			}
		}
	}
}
```
This class is an event handler as usual, that you have to register as usual too.
The Mamerto class is a class which contains info about each participant, like in this case the Player object associated. The main UHC plugin instance can be accessed as done before. The Juego instance is the game that is currently running, and there you can get some other info, this time I got an arraylist of all the Mamerto participating.
Finally, you should export the plugin as a normal spigot plugin and drop it to your plugins folder as just another plugin.