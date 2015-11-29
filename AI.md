The 2048 AI
===========

## The basic method
The basic method is recursion, using a statistical framework (or I should say a probabilistic framework). The current artificial intelligence tests for simple things like 
* The number of empty spaces (more is better);
* Whether or not the high value is in the corner (this is desirable);
* If there is a decreasing progression from the high-valued corner to smaller values. This is called regularity.

This is not a currently a strong approach. I have gotten to the low 30,000's but have yet to get a win. The concentration of high-valued tiles is diffuse and positionally unstable. I have some ideas to change this in the next gen AI.

## Some concepts

1. **Distance** Distance is the idea notion of how far away pieces are. We are instilling a metric into our system and this will have some desired consequences. We define the metric as follows: Given two positions (x1, y1) and (x2, y2), the distance is (|x1-x2| + |y1 -y2|). This clearly defines a metric in the mathematical sense.
    'Good' positions will typically have same-valued tiles close to one another; the larger the tile value, the more important this is. This will be useful in the next gen AI.

2. **Regularity** Regularity is a weak version of Normality, which is defined below. It is not a property that is true or false, but rather a property that a position can have some quantity of. First, for a board to be regular (i.e not have zero regularity) the high-valued piece must be located in a corner (for now assume there is only one such piece). Next, it must have a side adjacent to the high-valued corner that is ordered. The number of tiles that fit this order is the degree of regularity. For example, the board with top values | 4 | 4 | 8 | 16 | and all else zeros has regularity degree 4 (here we use <= instead of < in our comparisons). If the number below the left-hand 4 is less than or equal to 4 then this would have regularity 5 -- we snake back and forth until we get a zero or a value greater than the previous tile's value.

3. **Normality** Normality is the same as regularity with the additional constraint that each tile in the progression (from low to high) is one-half it's predecessor. So the following progression has normality of 3: | 16 | 8 | 4 | 8 |. This is _very_ desirable since we just need to get the lowest value to promote and then all of the other values promote. 