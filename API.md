# Initializing
Firstly, we need to initialize the API.
```java
GiveawaysAPI api = new GiveawaysAPI();
```
# Methods
After initializing the API, there are a few methods that you can use.

```java
public List<Giveaway> getGiveaways() {

}
```
# Events
There are specific events which you can use as well.

```java
@EventListener
public void onGiveawayEdit(GiveawayEditEvent e) {
         
}

@EventListener
public void onGiveawayEnd(GiveawayEndEvent e) {
         
}

@EventListener
public void onGiveawayEnter(GiveawayEnterEvent e) {
         
}

@EventListener
public void onGiveawayStart(GiveawayStartEvent e) {
         
}

@EventListener
public void onGiveawaysPluginReload(GiveawaysPluginReloadEvent e) {
         
}
```