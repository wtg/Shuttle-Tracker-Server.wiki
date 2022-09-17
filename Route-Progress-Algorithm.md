This is incomplete, but it’s the basic framework for determining a bus’s progress along a route. The calculation is performed with the assumption that the bus is near a valid route at all times:

1. Find the route segment closest to the bus
  - We perform a search for the two nodes (stops) closest to the bus such that the two nodes are connected by a single edge and there are no obstructions between that single edge and the bus. We might also need to verify that the bus can be mapped “between” the nodes, which we could do by comparing the difference in direction between the edge and the bus (if we have that information).
2. Find the distance from the bus to the edge
  - We find the distance from the bus to the edge by calculating the height of the triangle formed by the locations of the two nodes and the location of the bus.
3. Map the bus’s position to a point on the route segment
  - For this, we need to find the point on the edge between the nodes such that the edge formed between said point and the bus’s location is perpendicular to the edge between the nodes. Once we have that point, we can use its location to calculate the bus’s progress along that route as a percentage.

