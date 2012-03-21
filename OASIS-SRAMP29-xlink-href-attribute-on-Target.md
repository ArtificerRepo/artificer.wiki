Reference: OASIS JIRA entry [SRAMP-29](http://tools.oasis-open.org/issues/browse/SRAMP-29)

# Description
Based on discussion in the March 16, 2011 meeting it was decided that the import of XLink in the core model schema was not needed as there was no reference to XLink in the schema itself. This led to more discussion around the examples in the Atom Binding document. In particular Example 2 in the atom binding document has an element &lt;sramp:Target&gt; with an attribute of XLink where the target URL is fully qualified but the content of the element is just the UUID of the target. 

We agreed to raise an issue to have further discussion on this topic and determine if we need to have the XLink attribute or if we should include in the content of the target element the fully qualified URL.

# Background
A Target element is used to build relations between S-RAMP artifacts. The value field contains a String referencing the UUID value of the target artifact. As show in Figure 1, Target can have any number of attributes.

    <xsd:complexType name="target">
      <xsd:simpleContent>
        <xsd:extension base="xsd:string">
          <xsd:anyAttribute namespace="##any" />
        </xsd:extension>
      </xsd:simpleContent>
    </xsd:complexType>

_Figure 1. XSD Fragment showing the current definition of the Target element._

In the atom binding specification an example use of target is listed in Figure 2.

    <s-ramp:target xlink:href=”http://example.org/s-ramp/xsd/XsdDocument/aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaa6b”>
        aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaa6b
    </s-ramp:target>

_Figure 2. XML Fragment showing the use of the Target element.

