Reference: OASIS JIRA entry [SRAMP-1](http://tools.oasis-open.org/issues/browse/SRAMP-1)

# Description

"Someone needs to review the documents and evaluate the relationships that are described in the text and the tables. Especially the table in Appendix E of the Foundation Document. The determination needs to be made whether or not the XML Schemas as they exist completely describe those relationships or if we need to make modifications to the schemas to more completely define the relationship or if we need to find an other mechanism altogether to define the relationships. This was Issue-001 from the contributed issues document. 

The relationships as described in the Foundation Document may or may not be able to be fully represented in schema. The relationships need to be looked in to and evaluated to make sure that all relationships defined in the foundation document and possibly the atom document can be properly described in the XML Schemas. If they can not be properly described then we may need to explore other mechanism to better model these relationships."

# Background
The foundation document contains UML diagrams specifying relationships between the various artifacts. For example the core model is represented by figure 1.

![core model uml](https://github.com/Governance/s-ramp/raw/oasis-spec-s-ramp-1/simple/images/core-model-original.png)

_Figure 1. Core Model UML as shown in the Foundation Document Specification Document._

Note the relationship named 'relatedDocument' between DerivedArtifactType and DocumentArtifactType. This specifies that the DerivedArtifactType can have a reference to a DocumentArtifactType. The [coremodel.xsd](https://github.com/Governance/s-ramp/raw/oasis-spec-s-ramp-1/s-ramp-api/src/main/resources/s-ramp/coremodel.xsd) models this relationship using a Target element, where that target element is defined as a complexType with a String value with any number of attributes:

    <xsd:complexType name="target">
        <xsd:simpleContent>
            <xsd:extension base="xsd:string">
                <xsd:anyAttribute namespace="##any" />
            </xsd:extension>
        </xsd:simpleContent>
    </xsd:complexType>

_Figure 2. Definition of the target element._

the atom-binding document shows a valid XML fragment, where 'aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaa6b' is a reference to a uuid value of a XsdDocument in this case. Also it contains one attribute 'href' in the 'xlink' namepace.
 
    <s-ramp:target xlink:href="http://example.org/s-ramp/xsd/XsdDocument/aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaa6b">
        aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaa6b
    </s-ramp:target>

_Figure 3. XML Fragment of a target._

Now we generate java objects from the given xsd and then generate the UML representation of these objects

![core model generated UML](https://github.com/Governance/s-ramp/raw/oasis-spec-s-ramp-1/simple/images/core-model-uml-from-xsd.png)


