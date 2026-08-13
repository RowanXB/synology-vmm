# Synology VMM API Map

Source: parsed from `Virtualization 2.7.0-12229` on a Synology VMM test system on 2026-05-25.

Use this as a local reference, not a permanent upstream contract. Re-query the NAS after DSM or VMM upgrades.

## Quick Command

List registered VMM APIs:

```bash
sudo -n /usr/syno/bin/synowebapi --exec api=SYNO.API.Info method=query version=1 query=all \
  2>/dev/null | grep -o 'SYNO.Virtualization[^" ]*' | sort -u
```

Parse method definitions from installed VMM `.lib` files:

```bash
sudo -n jq -r 'to_entries[]
  | select(.key|test("^SYNO\\.(Virtualization|VMMDR)"))
  | .key + ": " + (.value.methods | to_entries | map(.value[] | keys[0]) | unique | join(","))' \
  /var/packages/Virtualization/target/webapi/SYNO.Virtualization.lib \
  /var/packages/Virtualization/target/webapi/SYNO.Virtualization.API.lib \
  /var/packages/Virtualization/target/webapi/SYNO.VMMDR*.lib
```

## Practical Capability Groups

### Simple Automation Namespace

`SYNO.Virtualization.API.Guest`

- `create`
- `delete`
- `get`
- `list`
- `set`
- `vdisk_add`
- `vdisk_del`
- `vdisk_edit`
- `vnic_add`
- `vnic_del`
- `vnic_edit`

`SYNO.Virtualization.API.Guest.Action`

- `clone`
- `poweroff`
- `poweron`
- `shutdown`

`SYNO.Virtualization.API.Guest.Image`

- `create`
- `delete`
- `list`

`SYNO.Virtualization.API.Host`

- `list`

`SYNO.Virtualization.API.Network`

- `list`

`SYNO.Virtualization.API.Storage`

- `list`

`SYNO.Virtualization.API.Task.Info`

- `clear`
- `get`
- `list`

### Full VMM Namespace

`SYNO.Virtualization.Cluster`

- `avoid_timeout`
- `check_exist`
- `check_multi_host_upload`
- `check_status`
- `check_upload_tmp_dir`
- `clean_env`
- `clear_poll_task`
- `create`
- `delete`
- `get`
- `get_guest`
- `get_host`
- `get_progress`
- `get_repo`
- `get_total_progress`

`SYNO.Virtualization.Guest`

- `cal_migrate_res`
- `check_availability`
- `check_import`
- `check_local_mem`
- `check_mac`
- `check_replica_state`
- `check_stor_migrate`
- `create`
- `delete`
- `gen_mac`
- `get`
- `get_basic`
- `get_privilege`
- `get_setting`
- `get_user_count`
- `host_set`
- `import`
- `import_hybrid_src`
- `list`
- `list_basic`
- `list_resource`
- `read_ovf`
- `set`
- `usb_list`

`SYNO.Virtualization.Guest.Action`

- `can_save`
- `cancel_stor_migrate`
- `check_host_resource`
- `check_move`
- `check_poweron`
- `clone`
- `discard`
- `export`
- `move`
- `pwr_ctl`
- `reset`
- `restore`
- `save`

`SYNO.Virtualization.Guest.Image`

- `check_server`
- `create`
- `default_image_repo_get`
- `default_image_repo_set`
- `delete`
- `edit`
- `list`
- `upload_and_create`

`SYNO.Virtualization.Guest.P2V`

- `auto_select_host`
- `check_import`
- `export_disks`
- `open_in_vm`
- `record_screen`
- `repo_p2v_speed_get`

`SYNO.Virtualization.GuestProtect.Plan`

- `can_do`
- `create`
- `delete`
- `edit`
- `failover`
- `list`
- `reprotect`
- `sched_act`
- `switchover`
- `sync_stop`
- `test_sync_stat`

`SYNO.Virtualization.GuestProtect.Policy`

- `create`
- `delete`
- `get`
- `list`
- `set`

`SYNO.Virtualization.GuestProtect.Snap`

- `can_do`
- `clone`
- `clone_start`
- `create`
- `create_start`
- `delete`
- `delete_start`
- `get`
- `list`
- `list_all`
- `list_basic`
- `restore`
- `restore_start`
- `set`
- `sync`
- `transfer`
- `transfer_start`

`SYNO.Virtualization.HA`

- `disable`
- `enable`
- `host_evacuate`
- `host_evacuate_check`
- `list_host`
- `set`

`SYNO.Virtualization.HA.Setting`

- `get`
- `set`

`SYNO.Virtualization.Host`

- `add`
- `add_pre_check`
- `check_available`
- `check_credential`
- `check_deletable`
- `get`
- `get_resource`
- `get_setting`
- `get_tmp_token`
- `list`
- `list_avail_server`
- `list_basic`
- `list_import_data`
- `login`
- `logout`
- `net_analyze`
- `remove`
- `set`
- `set_prefer_connect`

`SYNO.Virtualization.License`

- `check_server_connectable`
- `get_purchase_params`

`SYNO.Virtualization.License.Pro`

- `activate`
- `add_trial`
- `check_if_no_pro`
- `get`
- `list`
- `register_and_activate`
- `remove_invalid_setting`
- `update_cache`

`SYNO.Virtualization.License.VDSM`

- `activate`
- `deactivate`
- `get_ds_info`
- `get_license_info`
- `list`
- `map`
- `registration`
- `try_map`
- `unmap`
- `update_cache`

`SYNO.Virtualization.Log`

- `clear`
- `export`
- `list`

`SYNO.Virtualization.Network`

- `create`
- `delete`
- `get`
- `list`
- `list_avail_interface`
- `set`

`SYNO.Virtualization.Network.SRIOV`

- `validate`

`SYNO.Virtualization.Package`

- `list`

`SYNO.Virtualization.Repo`

- `check_deletable`
- `check_empty`
- `create`
- `delete`
- `force_create`
- `get`
- `import_create`
- `list`
- `list_avail_volume`
- `set`

`SYNO.Virtualization.Setting.General`

- `get`
- `set`

`SYNO.Virtualization.Setting.Notify`

- `get`
- `get_smtp_status`
- `send_testmail`
- `set`

`SYNO.Virtualization.Setting.UI`

- `get_column`
- `set_column`

`SYNO.Virtualization.Sharing.VNC`

- `can_connect`
- `can_create`
- `cleanup_invalid`
- `connected_claim`
- `delete`
- `get`
- `list`
- `set`

`SYNO.Virtualization.User`

- `get_login_info`

`SYNO.Virtualization.Utils`

- `activate_mem_cache`
- `check_vnc_connected`

## VMMDR / Protection Plan Namespace

`SYNO.VMMDR.Plan`

- `can_cleanup_testfailover`
- `can_commit_failover`
- `can_delete`
- `can_edit`
- `can_export`
- `can_failover`
- `can_import`
- `can_reprotect`
- `can_switchover`
- `can_sync`
- `can_testfailover`
- `can_undo_failover`
- `check_remote_conn`
- `cleanup_testfailover`
- `commit_failover`
- `create`
- `delete`
- `edit`
- `export`
- `failback`
- `failover`
- `get`
- `get_op_profile`
- `get_poll_task`
- `import`
- `info`
- `list`
- `pause`
- `refresh`
- `relay`
- `reprotect`
- `stop`
- `stop_poll_task`
- `switchover`
- `sync`
- `testfailover`
- `undo_failover`

`SYNO.VMMDR.Plan.MainSite`

- `can_cleanup_testfailover`
- `can_create`
- `can_edit`
- `can_export`
- `can_failover`
- `can_reprotect`
- `can_switchover`
- `can_sync`
- `can_testfailover`
- `create`
- `edit`
- `export`
- `reprotect`
- `stop`
- `switchover`
- `sync`
- `unsync_size`

`SYNO.VMMDR.Plan.DRSite`

- `backup_conf`
- `can_cleanup_testfailover`
- `can_create`
- `can_edit`
- `can_export`
- `can_failover`
- `can_import`
- `can_reprotect`
- `can_switchover`
- `can_sync`
- `can_testfailover`
- `cleanup_testfailover`
- `create`
- `create_target_name`
- `edit`
- `failover`
- `import`
- `receive_snapshot`
- `reprotect`
- `switchover`
- `sync`
- `testfailover`

`SYNO.VMMDR.Plan.Site`

- `add_log`
- `can_delete`
- `check_replica_conn`
- `check_supported`
- `delete`
- `edit`
- `get_setting`
- `info`
- `list`
- `list_snapshot`
- `notify`
- `pause`
- `set`
- `set_setting`
- `stop`

`SYNO.VMMDR.Topology`

- `get`
- `list`
- `query`
- `refresh`
- `set`
- `update`

`SYNO.VMMDR.Credential`

- `reverse_set`
- `set`
- `test_cred_id`
- `test_set`

`SYNO.VMMDR.Btrfs.Replica`

- `create`
- `delete_subvol`
- `get`
- `get_remote_snap_path`
- `list_snap`
- `receive`
- `set_direction`
- `set_token`
- `start_recv_server`
