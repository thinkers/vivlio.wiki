[TOC]

## Text Encoding Initiative (TEI)

an open standard for the representation of texts in digital form. Its chief deliverable is a set of Guidelines which specify encoding methods for machine-readable texts, 

chiefly in the humanities, social sciences and linguistics. 

TEI Guidelines have been widely used by libraries, museums, publishers, and individual scholars to present texts for online research, teaching, and preservation. In addition to the Guidelines themselves, the Consortium provides a variety of resources and training events for learning TEI, information on projects using the TEI, a bibliography of TEI-related publications, and software developed for or adapted to the TEI.

[]()



## Persons

Contains a list of persons mentioned in the book

```xml
<person xml:id="c_julius_caesar" sex="m" age="adult" role="emperor">
    <persName xml:lang="en" sort="1">Julius Caesar</persName>
    <persName xml:lang="la">Gauis Iulius Caesar</persName>
    <!-- http://www.tei-c.org/release/doc/tei-p5-doc/en/html/examples-birth.html -->
    <birth when="-0100-07-13">
        13 July 100 BC
        <placeName>
            <!-- http://www.tei-c.org/release/doc/tei-p5-doc/en/html/examples-settlement.html -->
            <settlement type="city">Rome</settlement>
            <!--http://www.tei-c.org/release/doc/tei-p5-doc/en/html/examples-country.html -->
            <country key="IT">Italy</country>
        </placeName>
    </birth>
    <death when="-0044-04-15">
        15 March 44 BC
        <placeName>
            <settlement type="city">Rome</settlement>
            <country key="IT">Italy</country>
        </placeName>
    </death>
    <figure>
        <graphic url="http://www.europeana.eu/portal/record/2020903/KAS101.html" />

        <head>Gauis Iulius Caesar</head>
        <figDesc>Head of Gauis Iulius Caesar</figDesc>
        <bibl>
            <availability>
                <licence></licence>
                <licence target="http://creativecommons.org/licenses/by/3.0/" notBefore="2013-01-01">
                    Attribution 3.0 Unported (CC BY 3.0)
                </licence>
            </availability>
        </bibl>
    </figure>
    <note type="fingertip">
        <p>Gaius Julius Caesar was a Roman statesman, general and notable author of Latin prose. He played a critical role in the events that led to the demise of the Roman Republic and the rise of the Roman Empire.</p>
    </note>
</person>

```
