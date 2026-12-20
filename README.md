# Green Logistics: Last Mile Delivery

Green Logistics is a serious management game about **sustainable last-mile delivery**.

Players manage urban deliveries by selecting orders, vehicles, and routes while balancing:

* CO₂ emissions
* Profit
* Customer satisfaction
* Delivery time
* Vehicle and operational restrictions

The goal is to show that logistics decisions cannot be evaluated only by speed or cost, since environmental impact and operational conditions also affect performance.

## Gameplay

For each delivery, the player:

1. Selects an order
2. Chooses a suitable vehicle
3. Compares **Fast, Cheap, and Green** route alternatives
4. Dispatches the delivery
5. Observes the effects on CO₂, profit, time, and customer satisfaction

The current fleet includes bicycles, electric cargo bikes, electric vans, diesel vans, and refrigerated diesel vans.

Dynamic conditions such as weather, traffic, vehicle restrictions, fuel costs, and delivery requirements can also affect the available decisions.

## Technologies

* Unity 6
* C#
* Python
* CSV-based gameplay data collection

The project was initially prototyped in Godot before being migrated to Unity.

## Project Status

The project is currently in **beta and active development**. The main gameplay loop is functional, while balancing and usability improvements are still being made.

### In Progress

The previous vehicle **Well-to-Wheel (WTW) CO₂ emission values will be used again**, while the daily CO₂ target and related thresholds will be adjusted accordingly.

This is currently the most important balancing issue because the CO₂ system strongly influences and can dominate the overall gameplay. The aim is to maintain meaningful environmental constraints without making CO₂ the only factor determining player decisions.

## Future Work

Planned improvements include:

* Larger map
* Larger vehicle fleet
* More technologies and upgrades to purchase
* Improved tutorial
* Better gameplay balancing
* Clearer event system and notifications

User testing showed that the **event system was difficult to understand**, so future versions will simplify how events and their effects are presented to players.
