![image](https://cloud.githubusercontent.com/assets/2152766/5592106/4fa3d6b2-91ac-11e4-8740-c8538d9be9de.png)

For an interface, the `arm` will provide for a matrix with which the `hand` will "connect" with and let it drive it's overall motion.

| Object   | Attribute   | Direction
|----------|-------------|-------
| Hand     | Matrix      | \<in>
| Arm      | Matrix      | \<out>

To accomplish this, we will create an attribute on each asset, one attribute will `emit` information from an object internal to the asset and the other will `connect` to this stream of information.

### [`Gathering requirements ->`](Gathering requirements)