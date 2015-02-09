## Software Design

### Data Modelling
The first step in developing the application requires involves defining the data model(s). 

#### Internal data

**1. A clothing item**

The first thing that need to be modeled in our application is a _clothing item_. Each clothing item that the users adds to its wardrobe will be represents as an _RDF assertion_ of the form: 

<img src="https://raw.githubusercontent.com/riquack/semcloth/master/wiki-resources/images/clothing-item.png" alt="An image representing the and RDF assertion for a clothing item." />

Here, **clothing item** is represented by things like: shoes, skirt, shirt, jeans, etc. Each clothing item can have different **characteristics** like: fabrics, color, size, texture, manufacturer, etc. In the end, we have a **value** for each characteristic of the clothing item -- the value can be both literal or resource like: _red_ or _<http://dbpedia.org/resource/Red>_ for the color characteristic, and similar.

**2. The Wardrobe**

Going a step further, we need to model the wardrobe for a user. In essence, an wardrobe will contain a set of clothing items, which are in fact represented by a set of RDF assertions. As such, an wardrobe will be represented by a _Named RDF Graph_, which will be identified uniquely to correspond to the ID of the user. This will enable us to infer recommendation for a user taking into account only the clothing items relevant to him -- those that constitute his wardrobe. Following, we depict the modelling of the wardrobe:

<img src="https://github.com/riquack/semcloth/blob/master/wiki-resources/images/wardrobe.png" alt="An image depicting the representation of an wardrobe as a Named RDF Graph." />

**3. All the Wardrobes**

The final step in modelling the data is the conceptual representation of the wardrobes for all the users. Since each user has its wardrobe store in a Named RDF Graph, this naturally leads to the concept of _RDF Dataset_, which is comprised by zero or more Named RDF Graph an at most an unnamed one. As such, and the RDF Dataset will be comprised by all the wardrobes the users of our application have. Following, we depict the modelling of all the wardrobes:

<img src="https://github.com/riquack/semcloth/blob/master/wiki-resources/images/all-the-wardrobes.png" alt="An image depicting the representation of all the wardrobes as an RDF Dataset." />

**4. Clothes ontology**

In order to be able to make clothing recommendations to the user, we need to develop an ontology that takes into consideration the various hierarchical and relational aspects of the clothes. For example: the events at which a particular class of clothing items can be used, weather restrictions for certain types of fabrics (_e.g._, cashmere, silk, etc.), and similar considerations. 

The ontology also need to reflect the existing vocabulary that we can use when the users adds clothing items to his wardrobe. 

The ontology will also act as a binder between existing -- external -- ontologies, in order to provide a common framework in which we can make inferences.

#### External Data

**Clothing Items Ontology**

We did not find one yet.

**GeoNames Ontology**

We can use this ontology in order to add semantic information to our data from a geographical standpoint. This will entail us to make recommendation that are nearby of the user, take into consideration to season in the respective location an similar aspects.

**Maps Image APIs**

We will use this APIs to embed a Google Maps image in order to pinpoint the locations of the stores recommended to the user.

**Places API**

This API will be used to obtain information about nearby store for a particular geographical location.


### Software Architecture

The system will be structured according to an N-Tier Architecture, according to the following graphical representation:

<img src="https://github.com/riquack/semcloth/blob/master/wiki-resources/images/architecture.png" alt="An image depicting the architecture of the system." />

### REST API
http://tinyurl.com/semcloth-raml
