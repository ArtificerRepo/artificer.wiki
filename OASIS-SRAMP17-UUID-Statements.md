Reference: OASIS JIRA entry [SRAMP-17](http://tools.oasis-open.org/issues/browse/SRAMP-17)

# Description
Issue-017 from the contributed issues document 

Clarification of UUID statement for atom:id in section 2.3.5.1 of Atom Doc. When doing a POST it states 
If a UUID is not supplied, the server SHALL create one. This needs to be clarified with respect to atom:id 
and possibly other required atom required properties. 

This should be looked in to further. There is a possibility that we may have some inconsistencies with the 
ATOM specs and we should verify that we have not missed any. 

# Background
See also : http://tools.ietf.org/html/rfc4287#section-4.1.2 

  * atom:entry elements MUST contain exactly one atom:id element 
  * atom:entry elements MUST contain exactly one atom:title element. 
  * atom:entry elements MUST contain exactly one atom:updated element. 
  * atom:entry elements MUST contain one or more atom:author elements, 
      unless the atom:entry contains an atom:source element that 
      contains an atom:author element or, in an Atom Feed Document, the 
      atom:feed element contains an atom:author element itself. 
  * atom:entry elements MUST contain an atom:summary element in either 
      of the following cases: 
      * the atom:entry contains an atom:content that has a "src" 
         attribute (and is thus empty). 
      * the atom:entry contains content that is encoded in Base64; 
         i.e., the "type" attribute of atom:content is a MIME media type 
         [MIMEREG], but is not an XML media type [RFC3023], does not 
         begin with "text/", and does not end with "/xml" or "+xml". 

The &lt;entry&gt; required field is on the *response* (not the request), and so as long as the response has them we should be fine.

# Recommendation Conclusion
Nothing to be done.

# Conclusion
We are fine the way it is currently.
