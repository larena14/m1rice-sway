## Setting an 80% Battery Charge Limit on Asahi Linux

**1. Apply the limit immediately**

```bash
echo 80 | sudo tee /sys/class/power_supply/macsmc-battery/charge_control_end_threshold
```

The battery stops charging at 80%. This lasts until reboot.

**2. Make it persistent with udev**

```bash
echo 'SUBSYSTEM=="power_supply", KERNEL=="macsmc-battery", ATTR{charge_control_end_threshold}="80"' | sudo tee /etc/udev/rules.d/10-battery.rules
```

Reboot, or reload the rules without rebooting:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=power_supply
```

**3. Verify**

```bash
cat /sys/class/power_supply/macsmc-battery/charge_control_end_threshold
```

It should return `80`.

**4. Check charging state**

```bash
cat /sys/class/power_supply/macsmc-battery/status
```

`Not charging` or `Full` means the limit is working. `Charging` while above 80% means it is not.

**5. Restore full charging**

```bash
echo 100 | sudo tee /sys/class/power_supply/macsmc-battery/charge_control_end_threshold
sudo rm /etc/udev/rules.d/10-battery.rules
```

The driver supports only 80% and 100% as end thresholds, and requires system firmware 13.0 or newer.
