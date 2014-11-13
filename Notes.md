### Several notes regarding project development.

* Recomandari privind modul de intretinere a hainelor.

* Putem oferi utilizatorului optiunea de a asocia si o poza -- eventual facuta de el -- articolului vestimentar introduct in garderoba sa. Apoi ii cerem detalii despre el, iar noi in spate facem inferente pe baza caracteristicilor (metadatele), si ii aratam poza, sa fie cat mai sugestiv.

* Entailnment regimes: http://www.w3.org/TR/rdf11-mt/

* SPARQL Entailnment regimes: http://www.w3.org/TR/sparql11-entailment/

* Obtain info about the user: geolocation -- ontology for this, obtain current season based on his geolocation, age, sex, culture, etc.;

* Data modelling; 
* Web Services for: stores recommendation, weather prediction and status, possible Facebook Graph,  
* SOA;
* REST API;
* 

* The clothing items must be conceptualized; we need to develop an ontology / knowledge graph / vocabulary for the clothes combining options; each clothing item needs to have several characteristics, including but not limited to: fabrics, color, size, texture, manufacturer, etc.; in the ontology we will refer to each item through IRIs, not literals;

* We must create constraints function of the user preferences, then build a query and obtain all the clothing items that conform to the specified constraints, and the possible combinations;

* The wardrobe can be stored in a triple store; each item in the wardrobe will be represented by an RDF assertion; this will enable us to make inferences;

* The information regarding the wardrobe of an user will be stored in an Named RDF Graph, all the wardrobes (of all the users) forming an RDF dataset;

* SPARQL+ has add, modify and delete capabilitiesș
* Pay attention to non-functional aspects:
 * scalability considerations (horizontal especially);
 * caching;
 * CDN (for the images);
 * replication;
 * load balancing;
 * availability;
 * availability zones (geographical);
 * make the components stateless and create middleware for handling requests flow;
 * 
 
* N-Tiered System + Middleware;

* We can offer advices for the user on how the maintain his clothes, etc.;
* Machine Learning in order to make recommendations on the basis of the feedback obtained from the users: likes/dislikes; or on the similar articles that users have; recommend shops -- Google Maps;

* Option to clear learned user preferences: (dis)liked history;

