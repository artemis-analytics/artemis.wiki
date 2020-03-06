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
    """
    This method handles building
    the handler. 
    """
    hndlr = logging.StreamHandler() # Instantiate handler
    hndlr.setLevel(logging.INFO) # Set logging level
    self.logger.addHandler(hndlr) # Pass handler instance to logger

  def call_extern(self):
    """
    The external module is called
    from this method here.
    """
    ext = ExternalModule() # Instantiate External
    ext.generate_log_events() # Run

if __name__ == "__main__":
  cc = CallingClass()
  cc.instantiate_handler()
  cc.call_extern()
```

ExternalPackageWithModule.py:
```python
import logging

class testing():
"""
This class is our extern
class that we want to get
log events from.
"""

  def __init__(self):
    self.logger = logging.getLogger("test_logger.testing.testing)
    self.logger.info("Instantiated...")

  def generate_log_events(self):
    """
    Runs loop of logging activity.
    """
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

Currently, Artemis uses a modified variant of this approach, which involves the use of a custom logging facility. Further developments to the system, particularity external packages (ie: Artemis-Faker) will use the method described above. Following this approach allows individual modules to "snap in" to the existing logger, while also retaining the ability to run as fully independent modules.