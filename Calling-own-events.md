Sometimes it's useful to call custom events. Calling a custom event is pretty basic
```java
Cloud.getInstance().getEventManager().callEvent(new MyCustomEvent())
```

You custom event class has to implement the **Event** Interface. 

```java
import org.centauri.cloud.cloud.event.Event;

public class MyCustomEvent implements Event {

}
```

Since your custom event is just a normal class, you can add properties while construction and get them when listening for events. 

```java
package org.centauri.cloud.cloud.event.events;

import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.centauri.cloud.cloud.event.Event;
import org.centauri.cloud.cloud.player.Player;

@RequiredArgsConstructor
public class MyCustomEvent implements Event {

	// this is just a sample property
	@Getter private final long eventTime;

}
```