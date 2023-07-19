Aby użyć adnotacji @Slf4j należy mieć zainstalowanego Lombok w projekcie. 

@Slf4j - przykład użycia: 

@Configuration
@Slf4j
public class DatabaseConfiguration {

(...)

log.info("DatabaseLocation:" + DATABASE_LOCATION);

(...)

}
Używamy przed metodą, wewnątrz metody, poza metodą.


Logger logger - przykład użycia: 

public class DatabaseConfiguration {

private final Logger logger = LoggerFactory.getLogger(DatabaseConfiguration.class);

(...)

logger.info("DatabaseLocation:" + DATABASE_LOCATION);

(...)

}

