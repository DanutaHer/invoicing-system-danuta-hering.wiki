ObjectMapper - główna klasa wykorzystywana w JSON

ObjectMapper objecMapper = new ObjectMapper();

String invoiceAsJson = objectMapper.writeValueAsString(List.of(invoice));

Sustem.out.printIn(invoiceAsJson);