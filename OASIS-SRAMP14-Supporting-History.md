Reference: OASIS JIRA entry [SRAMP-14](http://tools.oasis-open.org/issues/browse/SRAMP-14)

# Description
Issue-014 from the contributed issues document 

Upgrade lastModified... attributes to support longer history of changes. 

Both lastModifiedTimestamp and lastModifiedBy currently are required and have a default cardinality of 1. 
The question is should we change these attributes in the Core Model to their own type and then have a 
sequence of them in the BaseArtifactType? 

# Background
Current the model support single attributes for LastModifiedTimestamp and lastModifiedBy. 

    <xsd:complexType abstract="true" name="BaseArtifactType">
        ...
        <xsd:attribute name="lastModifiedTimestamp" type="xsd:dateTime" use="required" />
        <xsd:attribute name="lastModifiedBy" type="xsd:string" use="required" />
        ...
    </xsd:complexType>
_Figure 1. Coremodel XSD Fragment showing the single attributes for lastModifiedTimestamp and lastModifiedBy._



# Recommendation


# Conclusion

