ObjectMapper - główna klasa wykorzystywana w JSON

ObjectMapper objecMapper = new ObjectMapper();

String invoiceAsJson = objectMapper.writeValueAsString(List.of(invoice));

Sustem.out.printIn(invoiceAsJson);


50 minuta - wykład 3 - pliki 


Formatowanie daty: 

objecMapper.registerModule(new JavaTimeModule());

objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);


