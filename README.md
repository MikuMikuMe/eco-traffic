# eco-traffic

Creating an intelligent traffic management system that optimizes signal timings to reduce congestion and carbon emissions is a complex task that would typically involve sophisticated algorithms and real-time data inputs. Below is a simplified version of such a system using Python. This program assumes the availability of traffic data (e.g., number of cars waiting at each signal) and adjusts signal timings accordingly. For demonstration purposes, we'll use a basic algorithm.

```python
import random
import time

class TrafficSignal:
    def __init__(self, location):
        self.location = location
        self.green_time = 30   # Default green light time in seconds
        self.red_time = 30     # Default red light time in seconds
        self.car_count = 0     # Number of cars waiting at the signal

    def update_car_count(self):
        """ Update the car count with a simulated random number of cars """
        try:
            self.car_count = random.randint(0, 50)  # Simulate car count update
            print(f"Updated car count at {self.location}: {self.car_count}")
        except Exception as e:
            print(f"Error updating car count at {self.location}: {e}")

    def adjust_timings(self):
        """ Adjust green and red light timings based on car count """
        try:
            if self.car_count > 40:
                self.green_time = 60  # Increase green time if traffic is heavy
                self.red_time = 15
            elif self.car_count < 10:
                self.green_time = 15  # Decrease green time if traffic is light
                self.red_time = 60
            else:
                self.green_time = 30  # Default timings
                self.red_time = 30
            print(f"Adjusted timings at {self.location}: Green Time = {self.green_time}s, Red Time = {self.red_time}s")
        except Exception as e:
            print(f"Error adjusting timings at {self.location}: {e}")

    def cycle_signal(self):
        """ Simulate a traffic signal cycle """
        try:
            print(f"Green light at {self.location} for {self.green_time} seconds.")
            time.sleep(self.green_time)  # Sleep to simulate green light duration
            print(f"Red light at {self.location} for {self.red_time} seconds.")
            time.sleep(self.red_time)    # Sleep to simulate red light duration
        except Exception as e:
            print(f"Error during signal cycle at {self.location}: {e}")

def main():
    # Create a list of traffic signals at different locations
    locations = ["Main St & First Ave", "Main St & Second Ave", "Main St & Third Ave"]
    signals = [TrafficSignal(loc) for loc in locations]

    try:
        while True:
            for signal in signals:
                signal.update_car_count()
                signal.adjust_timings()
                signal.cycle_signal()
    except KeyboardInterrupt:
        print("Exiting traffic management system.")
    except Exception as e:
        print(f"An error occurred in the main loop: {e}")

if __name__ == "__main__":
    main()
```

### Explanation:

- **TrafficSignal Class**: This class represents a traffic signal at a specific location and handles updating car counts, adjusting timings, and simulating signal cycles.
- **update_car_count**: Simulates updating the car count at the signal with a random number of cars.
- **adjust_timings**: Adjusts the traffic light timings based on the number of cars. Heavier traffic increases green light time.
- **cycle_signal**: Simulates the cycling of the green and red lights at the signal.
- **main() Function**: Initializes multiple traffic signals, regularly updates car counts, adjusts timings, and cycles the signals. It includes exception handling to manage errors and allow graceful exits with `KeyboardInterrupt`.

This program offers a basic framework; however, a real-world implementation would need to integrate with live traffic data sources and contain more sophisticated algorithms for determining optimal signal timings.