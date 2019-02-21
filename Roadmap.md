Note: this is a live document, reflecting our current view on the project direction.

# 2019 Roadmap

We are currently focusing in providing the full **adaptive white-box** threat model as part of ART. Some of the supported features would be:
* Expectation over transformations as strategy for breaking non-differentiable models and defenses.
* Capacity to attack a classifier that is protected by a detector while evading detection.
* Partial gradient propagation.

Another focus point is to support different **black-box** attack strategies, to be used with any of the existing evasion attacks. These include various techniques for gradient estimation when model gradients are not available.

Later this year we intend to make ART more general from multiple points of view, starting with supporting other **data types**.
