Welcome to the plugins wiki!

Table2Excel use demo 
export file xlsx and filename withoutout file extension
~~~JavaScript
var table2excel = new Table2Excel();
table2excel.export(document.querySelectorAll("table"), 'filename');
~~~

Table2Excel extend demo 

~~~JavaScript
Table2Excel.extend((cell, cellText) => {
    console.log(cell.className)
    if ('' == cell.className) {
        return { t: 's', v: cellText, s: { alignment: { horizontal: "center" } } };
    }
    if ((cell.className + "").indexOf("excel-ignore") > -1) {
        return { t: 's', v: "" };
    }
    if (cellText.length > 0 && !isNaN(cellText)) {
        if ((cell.className + "").indexOf("success") > -1) {
            return { t: 's', v: cellText, s: { alignment: { wrapText: true }, fill: { fgColor: { rgb: "dff0d8" } } } };
        }
        if ((cell.className + "").indexOf("danger") > -1) {
            return { t: 's', v: cellText, s: { alignment: { wrapText: true }, fill: { fgColor: { rgb: "f2dede" } } } };
        }
        if ((cell.className + "").indexOf("warning") > -1) {
            return { t: 's', v: cellText, s: { alignment: { wrapText: true }, fill: { fgColor: { rgb: "ffc107" } } } };
        }
        return { t: 's', v: cellText, s: { alignment: { wrapText: true } } };
    }

    return null;
});
~~~