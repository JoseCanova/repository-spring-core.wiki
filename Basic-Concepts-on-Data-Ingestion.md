<div style="width:100%;align:center;border:solid">
<h3>Data Ingestion as n-step task</h3>
<div>
<strong> <a href="https://tools.ietf.org/html/rfc4180">CSV</a> as Source of Data </strong>
<p><a href="//en.wikipedia.org/wiki/Comma-separated_values">CSV</a> is a common format of tabular data (each row corresponds to a tuple) for data exchange. For example on Postgres DB CSV format is used for export data content of a Table.<br /> The advantage of CSV files is that provides simplicity to process (aka parsing) the CSV content, since each tuple can be converted into a <a href="https://docs.oracle.com/javase/8/docs/api/java/util/Dictionary.html" target="new">Dictionary</a> like object on 2 steps (line processing , column processing).
<br />
Data Ingestion of a CSV file into a RDBMS (considering any RDBMS compliant engine) table can be done over a pipeline of an event oriented process (event means that a step in the processing pipeline will notify about its status of execution(e.g. prepare,run,halt,completed) using an Observer Pattern , a MQ Broker or a reactive stream all of are satisfactory technologies to support multi step processing).
<br />
Considering a CSV file is a 1 to 1 mapping over a RDBMS table, it also can be considered that a single tuple processing (aka CSV line) can be processed independently of the remaining lines of the CSV file. Which means that all lines are independent of each other.
<br />
A single point of attention of CSV format is that it's not carry the metadata of the tuple (collection of fields), it is conventioned that the metadata for CSV data is defined on other source of data, usually a SQL DDL of any format that describe the data format and its position in the CSV line.
<br />
So far, for CSV processing it's necessary that the data should be described (the metadata) in a object structure that is capable to convert, validate over programming constraints and interacts with the "target storage" (the RDBMS it self). 
<br />
In the current system was used the <a href="https://en.wikipedia.org/wiki/Plain_old_Java_object#:~:text=The%20term%20%22POJO%22%20initially%20denoted,JavaScript%20object%20of%20similar%20pedigree.">POJO Object Model</a>.  
</p>
</div>