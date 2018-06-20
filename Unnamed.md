javac src/module-info.java src/com/printer/impl/Printer.java -d dist/printer-impl
javac src/com/printer/client/PrinterClient.java -d dist/printer-client
java --illegal-access=permit --module-path dist/printer-impl --add-modules com.printer -cp dist/printer-client com.printer.client.PrinterClient