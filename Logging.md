Zum Loggen wird das Python Modul [logging](https://docs.python.org/3.5/library/logging.html) benutzt.

## Normales Anwenden:

`logger = logging.getLogger('fftf.server.Server')`

und dann

`logger.debug('debug message')`

`logger.info('info message')`

`logger.warn('warn message')`

`logger.error('error message')`

`logger.critical('critical message')`



## Bsp. Konfiguration für die Ausgabe:
(Wird zentral in der Server Klasse gemacht)

`fh = logging.FileHandler('spam.log')`

`fh.setLevel(logging.DEBUG)`

`ch = logging.StreamHandler()`

`ch.setLevel(logging.ERROR)`

`formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')`

`fh.setFormatter(formatter)`

`ch.setFormatter(formatter)`

`logger.addHandler(fh)`

`logger.addHandler(ch)`



Mehr Information im [Cookbook](https://docs.python.org/3.5/howto/logging-cookbook.html#logging-cookbook)