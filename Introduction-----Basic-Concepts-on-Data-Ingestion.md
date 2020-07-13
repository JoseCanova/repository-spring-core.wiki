<div style="width:100%;align:center;border:solid">
<h3>Data Ingestion as n-step task</h3>
<strong><p>Data Ingestion from a stream source can be processed as a n-step task oriented model.<br /><span>To simplify processing it is defined a single source object (aka. Base Object).
</span></p> </strong>
<div style="width:100%;align:center;border:solid">
<img src="https://scontent.fgru5-1.fna.fbcdn.net/v/t1.0-9/107930772_719317831972902_2973671691031671852_n.jpg?_nc_cat=105&_nc_sid=730e14&_nc_ohc=6O8ktyrPOo0AX_eUEPP&_nc_ht=scontent.fgru5-1.fna&oh=e1db4de54656f62d83a556633bd9b36c&oe=5F2FFE15" />
</div>
</div>
<div>
<strong> CSV as Source of Data </strong>
<p><a href="//en.wikipedia.org/wiki/Comma-separated_values">CSV</a> is a common format of tabular data (each row corresponds to a tuple) for data exchange. For example on Postgres DB CSV format is used for export data content of a Table.<br /> The advantage of CSV files is that provides simplicity to processing (aka parsing) the file content, since each tuple can be converted into a <a href="https://docs.oracle.com/javase/8/docs/api/java/util/Dictionary.html" target="new">Dictionary</a> like object on 2 steps (line processing , column processing).
<br />
Data Ingestion of a CSV file into a RDBMS (considering any RDBMS compliant engine) table can be done over a pipeline of event oriented process (event means that a step in the processing pipeline will notify that its completed using an Observer Pattern , a MQ Broker or a reactive stream all of are satisfactory technologies to support multi step processing).
<br />
Considering a CSV file is a 1 to 1 mapping over a RDBMS table, it also can be considered that a single tuple processing (aka CSV line) can be processed independently of the remaining lines of the CSV file. Which means that all lines are independent of each other.
<br />
A single point of attention of CSV format is that it's not carry the metadata of the tuple (collection of fields), it is conventioned that the metadata for CSV data is defined on other source of data, usually a SQL DDL of any format that describe the data format and its position in the CSV line.
<br />
So far, for CSV processing it's necessary that the data should be described (the metadata) in a object structure that is capable to convert, validate over programming constraints and interacts with the "target storage" (the RDBMS it self). 
<br />
In the current programming was being choose the POJO Object Model.  
</p>
</div>