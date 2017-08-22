To add a date with no text at all, it includes the following code:
  <div type="group">
                    <head>
                        <date when="1804-02-20">February 20 1804</date>
                    </head>
                </div>

To add a date under a person's name or a heading like 'Credit' or 'Debit'
<div type="group">
                    <head>
                        <date when="1804-02-20">February 20 1804</date>
                        <persName ref="#JohnWheeler">John Wheeler</persName>
                        <g ref="#afterName"/></head>
                    <list type="entry">
                        <item>
                            <g ref="#stItem"/>