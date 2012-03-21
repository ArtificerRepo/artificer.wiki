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

In Figure 2 the 'href' attribute contains a link reference to the referenced artifact in the S-RAMP repository. The 'href' attribute is in the [xlink](http://www.w3.org/TR/xlink/) namespace.

# Statement of the Problem
In 2.3.5.1 of the atom binding specification document it says: "The Core Model Schema in Appendix A of the Foundation Document defines the s-ramp:target type. The s-ramp:target element in the Core Model Schema terminates in the ##any attribute. The Atom Binding *requires* that server responses include an xlink:href attribute in the target element. The value of this attribute MUST contain a URL pointing to the target. During a publish operation, the link need not be included and the server MUST ignore it. See Example 2 above for more."

# Recommendation
It is recommended that we simply add the href attribute on the Target element (see Figure 3). We cannon make the use of the attribute required since it must be left out during publishing. However, on the response it MUST be populated and it will be populated in accordance to the [xlink specification](http://www.w3.org/TR/xlink/). 

    <xsd:complexType name="target">
      <xsd:simpleContent>
        <xsd:extension base="xsd:string">
          <xsd:attribute name="href" type="xlink:hrefType" />
          <xsd:anyAttribute namespace="##any" />
        </xsd:extension>
      </xsd:simpleContent>
    </xsd:complexType>

_Figure 3. XSD Fragment the Target element showing the added href attribute._

# Conclusion
We recommend the addition of a xlink:href attribute to the Target element, as shown in Figure 3. The updated [coremodel.xsd](https://github.com/Governance/s-ramp/blob/oasis-spec-s-ramp-29/s-ramp-api/src/main/resources/s-ramp/coremodel.xsd) can be found in the [oasis-spec-s-ramp-29 branch](https://github.com/Governance/s-ramp/tree/oasis-spec-s-ramp-29), along with the new [Target.java](https://github.com/Governance/s-ramp/blob/oasis-spec-s-ramp-29/s-ramp-api/src/main/java/org/s_ramp/xmlns/_2010/s_ramp/Target.java).
