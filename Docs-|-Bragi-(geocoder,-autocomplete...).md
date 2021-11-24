# Autocomplete




**GET**  https://www.qwant.plive/maps/geocoder/autocomplete

****Query parameters:****


* q : query

* lang :  lang to use in the query and to format results (optional, only local geographical names will be used by default).
Accepted values:  en,fr,de,it,es,br,ca


* limit : maximum number of results (default: 10)


* type[] : types of elements to return. Multiple values may be passed.
Accepted values:  poi,house,street,zone
For example to return both exact addresses (with house number) and streets:  ?type[]=house&type[]=street


* zone_type[] : types of zones to return (applicable only with type[]=zone)
Multiple values may be passed.
Accepted values:  country, country_region, state, state_district, city, city_district, suburb, non_administrative


**_Response_**:

https://www.qwant.plive/maps/geocoder/autocomplete?q=8%20rue%20de%20rivoli&lang=fr&type[]=house&type[]=street&limit=2
