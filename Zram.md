Enabling Zram :

```sh
sudo pacman -S zram-generator
```

```sh
sudo pacman -S zram-generator
exec_log "echo -e '[zram0]\nzram-size = ram / 4\ncompression-algorithm = zstd\nswap-priority = 10\nfs-type = swap' | sudo tee -a /etc/systemd/zram-generator.conf" "$(eval_gettext "Enabling Zram")"
```

In the given script, `zram-generator` is being installed and configured for a system that prioritizes gaming. The configuration in `/etc/systemd/zram-generator.conf` is tailored to optimize performance for gaming applications. Here's a breakdown of the configuration:

```
[zram0]
zram-size = ram / 4
compression-algorithm = zstd
swap-priority = 10
fs-type = swap
```

This setup indicates that:

- A Zram device (`zram0`) is created.
- The size of the Zram swap area is set to a quarter of the total RAM (`ram / 4`). Keeping the Zram partition small is intentional, as compression introduces overhead. For gaming-oriented systems, it's crucial to minimize this overhead to maintain high performance. By limiting the amount of RAM used for Zram, more physical RAM is available for gaming applications, which can be particularly beneficial for systems with limited memory.
- The `compression-algorithm` is set to `zstd` (Zstandard), known for its balance between compression ratio and speed. Zstandard offers efficient compression, helping to save RAM space without significantly impacting performance.
- `swap-priority` is set to `10`, indicating the priority of this swap area relative to others. A higher priority helps ensure that this swap space is used preferentially, but setting it to `10` is a way to control its usage carefully. In a gaming context, the goal is to avoid using compressed RAM as much as possible, since accessing data from the swap can be slower than accessing physical RAM. By carefully managing swap priority, the system aims to keep most game data in uncompressed RAM, maintaining faster access times and overall better performance.
- The `fs-type` is set to `swap`, specifying that this Zram device is used as swap space.

In summary, the configuration is designed with a focus on optimizing gaming performance. By carefully balancing the size and priority of the Zram swap area, the script aims to minimize the potential performance impacts of memory compression, ensuring that games run smoothly and efficiently.
