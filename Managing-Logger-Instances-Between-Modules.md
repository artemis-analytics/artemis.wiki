Instances of the Python 3.7 `logging` module may communicate with the `logging` instance of the module calling them. This is accomplished by means of a "stream handler". Below is a minimal code example illustrating how this would be implemented.

Main.py:
```python
import logging
import ExternalPackageWithModule

class CallingClass():
"""
This class will call our extern 
class and communicate with its
logger.
"""
  def __init__(self):
  """
  First objective is to instantiate
  this classes logger.
  """
    self.logger = logging.getLogger('test_logger')
    self.logger.setLevel(logging.INFO)

  def instantiate_handler(self):
    hndlr = logging.StreamHandler()
    hndlr.setLevel(logging.INFO)
    self.logger.addHandler(hndlr)

  def call_extern(self):
    ext = ExternalModule()
    ext.generate_log_events()

if __name__ == "__main__":
  cc = CallingClass()
  cc.instantiate_handler()
  cc.call_extern()
```

ExternalPackageWithModule.py:
```python
import logging

module_logger = logging.getLogger("test_logger.testing")

class testing():

  def __init__(
    self.logger = logging.getLogger("test_logger.testing.testing)
    self.logger.info("Instantiated...")

  def generate_log_events(self):
    for i in range(4):
      self.logger.info(str(i))
      self.logger.info("Bleep")
      self.logger.info("Bloop")
```

The output for this system will be as follows:
```
2020-03-06 13:09:33,966 - test_logger.testing.testing - INFO - Instantiated...
2020-03-06 13:09:33,966 - test_logger.testing.testing - INFO - 0
2020-03-06 13:09:33,966 - test_logger.testing.testing - INFO - Bleep
2020-03-06 13:09:33,966 - test_logger.testing.testing - INFO - 1
2020-03-06 13:09:33,966 - test_logger.testing.testing - INFO - Bleep
2020-03-06 13:09:33,966 - test_logger.testing.testing - INFO - 2
2020-03-06 13:09:33,966 - test_logger.testing.testing - INFO - Bleep
2020-03-06 13:09:33,966 - test_logger.testing.testing - INFO - 3
2020-03-06 13:09:33,966 - test_logger.testing.testing - INFO - Bleep
```