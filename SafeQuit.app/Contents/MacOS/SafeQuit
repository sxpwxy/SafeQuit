#!/bin/zsh
set -euo pipefail

readonly APP_TITLE="SafeQuit"
readonly V2RAYN_APP_NAME="v2rayN"
readonly V2RAYN_CONFIG_DIR="$HOME/Library/Application Support/v2rayN"
readonly V2RAYN_CONFIG_FILE="$V2RAYN_CONFIG_DIR/guiConfigs/guiNConfig.json"
readonly V2RAYN_PROXY_SCRIPT="$V2RAYN_CONFIG_DIR/binConfigs/proxy_set_osx_sh.sh"

SUPPORTED_PROXY_APPS=(
  "$V2RAYN_APP_NAME"
  "Clash Verge Rev"
  "Clash Verge"
  "ClashX Meta"
  "ClashX"
  "ClashFX"
  "V2rayU"
  "Surge"
)

is_app_installed() {
  local app_name="$1"
  [[ -d "/Applications/${app_name}.app" ]] || [[ -d "$HOME/Applications/${app_name}.app" ]]
}

is_app_running() {
  local app_name="$1"
  /usr/bin/osascript - "$app_name" <<'OSA'
on run argv
  set appName to item 1 of argv
  return application appName is running
end run
OSA
}

find_running_proxy_client() {
  local app_name
  for app_name in "${SUPPORTED_PROXY_APPS[@]}"; do
    if is_app_installed "$app_name" && [[ "$(is_app_running "$app_name")" == "true" ]]; then
      printf '%s' "$app_name"
      return 0
    fi
  done

  return 1
}

show_dialog() {
  local title="$1"
  local message="$2"
  local buttons_csv="$3"
  local default_button="$4"
  local icon_name="$5"

  /usr/bin/osascript - "$title" "$message" "$buttons_csv" "$default_button" "$icon_name" <<'OSA'
on run argv
  set alertTitle to item 1 of argv
  set messageText to item 2 of argv
  set buttonsCsv to item 3 of argv
  set defaultButton to item 4 of argv
  set iconName to item 5 of argv
  set AppleScript's text item delimiters to "||"
  set buttonList to text items of buttonsCsv
  set AppleScript's text item delimiters to ""
  activate
  if iconName is "stop" then
    set dialogReply to display dialog messageText with title alertTitle buttons buttonList default button defaultButton with icon stop
  else if iconName is "note" then
    set dialogReply to display dialog messageText with title alertTitle buttons buttonList default button defaultButton with icon note
  else
    set dialogReply to display dialog messageText with title alertTitle buttons buttonList default button defaultButton with icon caution
  end if
  return button returned of dialogReply
end run
OSA
}

show_info() {
  local title="$1"
  local message="$2"
  local icon_name="$3"
  /usr/bin/osascript - "$title" "$message" "$icon_name" <<'OSA'
on run argv
  set alertTitle to item 1 of argv
  set messageText to item 2 of argv
  set iconName to item 3 of argv
  activate
  if iconName is "stop" then
    display dialog messageText with title alertTitle buttons {"知道了"} default button "知道了" with icon stop
  else if iconName is "note" then
    display dialog messageText with title alertTitle buttons {"知道了"} default button "知道了" with icon note
  else
    display dialog messageText with title alertTitle buttons {"知道了"} default button "知道了" with icon caution
  end if
end run
OSA
}

current_proxy_summary() {
  local raw
  raw=$(/usr/sbin/scutil --proxy 2>/dev/null || true)
  local items=()

  [[ "$raw" == *"HTTPEnable : 1"* ]] && items+=("HTTP 代理")
  [[ "$raw" == *"HTTPSEnable : 1"* ]] && items+=("HTTPS 代理")
  [[ "$raw" == *"SOCKSEnable : 1"* ]] && items+=("SOCKS 代理")
  [[ "$raw" == *"ProxyAutoConfigEnable : 1"* ]] && items+=("PAC 自动代理")
  [[ "$raw" == *"ProxyAutoDiscoveryEnable : 1"* ]] && items+=("自动代理发现")

  if (( ${#items[@]} == 0 )); then
    return 0
  fi

  printf '%s\n' "${items[@]}"
}

quit_proxy_client() {
  local app_name="$1"
  /usr/bin/osascript - "$app_name" <<'OSA'
on run argv
  set appName to item 1 of argv
  tell application appName to quit
end run
OSA
}

wait_for_app_to_exit() {
  local app_name="$1"
  local attempts=0
  while [[ "$(is_app_running "$app_name")" == "true" ]]; do
    attempts=$((attempts + 1))
    if (( attempts > 20 )); then
      return 1
    fi
    /bin/sleep 0.5
  done
}

wait_for_proxy_to_clear() {
  local attempts=0
  local summary=""

  /bin/sleep 1

  while (( attempts < 8 )); do
    summary="$(current_proxy_summary)"
    if [[ -z "$summary" ]]; then
      return 0
    fi

    attempts=$((attempts + 1))
    /bin/sleep 0.5
  done

  printf '%s' "$summary"
  return 1
}

backup_v2rayn_config() {
  if [[ -f "$V2RAYN_CONFIG_FILE" ]]; then
    /bin/cp "$V2RAYN_CONFIG_FILE" "${V2RAYN_CONFIG_FILE}.bak"
  fi
}

set_v2rayn_mode_forced_clear() {
  [[ -f "$V2RAYN_CONFIG_FILE" ]] || return 1
  /usr/bin/perl -0pi -e 's/"SysProxyType"\s*:\s*\d+/"SysProxyType": 0/g' "$V2RAYN_CONFIG_FILE"
}

run_v2rayn_official_clear() {
  [[ -x "$V2RAYN_PROXY_SCRIPT" ]] || return 1
  /usr/bin/osascript - "$V2RAYN_PROXY_SCRIPT" <<'OSA'
on run argv
  set scriptPath to item 1 of argv
  return do shell script quoted form of scriptPath & " clear" with administrator privileges
end run
OSA
}

request_shutdown() {
  /usr/bin/osascript <<'OSA'
tell application "System Events"
  shut down
end tell
OSA
}

system_level_clear_fallback() {
  local cleanup_script
  cleanup_script=$(cat <<'SH'
set -euo pipefail
services=$(/usr/sbin/networksetup -listallnetworkservices | /usr/bin/tail -n +2 | /usr/bin/sed 's/^\*//' | /usr/bin/sed '/^[[:space:]]*$/d')
if [[ -z "$services" ]]; then
  echo "没有读到可用的网络服务，可能需要稍后手动检查。"
  exit 0
fi
count=0
while IFS= read -r service; do
  [[ -z "$service" ]] && continue
  /usr/sbin/networksetup -setwebproxystate "$service" off >/dev/null 2>&1 || true
  /usr/sbin/networksetup -setsecurewebproxystate "$service" off >/dev/null 2>&1 || true
  /usr/sbin/networksetup -setsocksfirewallproxystate "$service" off >/dev/null 2>&1 || true
  /usr/sbin/networksetup -setproxyautodiscovery "$service" off >/dev/null 2>&1 || true
  /usr/sbin/networksetup -setautoproxystate "$service" off >/dev/null 2>&1 || true
  count=$((count + 1))
done <<< "$services"
echo "已尝试清理 ${count} 个网络服务的代理设置。"
SH
)

  /usr/bin/osascript - "$cleanup_script" <<'OSA'
on run argv
  set shellText to item 1 of argv
  return do shell script shellText with administrator privileges
end run
OSA
}

run_admin_proxy_cleanup() {
  local client_name="${1:-}"
  local cleanup_result=""

  if [[ "$client_name" == "$V2RAYN_APP_NAME" ]] && is_app_installed "$V2RAYN_APP_NAME"; then
    if cleanup_result="$(run_v2rayn_official_clear 2>&1)"; then
      printf '%s' "$cleanup_result"
      return 0
    fi
  fi

  cleanup_result="$(system_level_clear_fallback 2>&1)" || return 1
  printf '%s' "$cleanup_result"
}

run_shutdown_flow() {
  local initial_proxy_summary
  initial_proxy_summary="$(current_proxy_summary)"

  local selected_client=""
  selected_client="$(find_running_proxy_client || true)"

  if [[ -z "$initial_proxy_summary" ]]; then
    local no_proxy_message
    local no_proxy_reply

    if [[ -n "$selected_client" ]]; then
      no_proxy_message=$'未检测到系统代理。\n\n退出 '"$selected_client"$' 后关机吗？'
      no_proxy_reply="$(show_dialog "$APP_TITLE" "$no_proxy_message" '退出并关机||取消' '退出并关机' 'note' || true)"
      [[ "$no_proxy_reply" == "退出并关机" ]] || exit 0

      quit_proxy_client "$selected_client" >/dev/null 2>&1 || true
      if ! wait_for_app_to_exit "$selected_client"; then
        show_info "$APP_TITLE" $'无法退出 '"$selected_client"$'。\n\n请手动退出后重试。' 'stop'
        exit 1
      fi

      request_shutdown
      exit 0
    fi

    no_proxy_message=$'未检测到系统代理。\n\n现在关机吗？'
    no_proxy_reply="$(show_dialog "$APP_TITLE" "$no_proxy_message" '关机||取消' '关机' 'note' || true)"
    if [[ "$no_proxy_reply" == "关机" ]]; then
      request_shutdown
    fi
    exit 0
  fi

  local initial_message
  if [[ -n "$selected_client" ]]; then
    initial_message=$'检测到系统代理。\n\n'"$initial_proxy_summary"$'\n\n退出 '"$selected_client"$' 并继续吗？'
  else
    initial_message=$'检测到系统代理。\n\n'"$initial_proxy_summary"$'\n\n继续清理吗？'
  fi

  local initial_reply
  initial_reply="$(show_dialog "$APP_TITLE" "$initial_message" '继续||取消' '继续' 'note' || true)"
  [[ "$initial_reply" == "继续" ]] || exit 0

  local remaining_summary="$initial_proxy_summary"
  if [[ -n "$selected_client" ]]; then
    quit_proxy_client "$selected_client" >/dev/null 2>&1 || true
    if ! wait_for_app_to_exit "$selected_client"; then
      show_info "$APP_TITLE" $'无法退出 '"$selected_client"$'。\n\n请手动退出后重试。' 'stop'
      exit 1
    fi

    if [[ "$selected_client" == "$V2RAYN_APP_NAME" ]]; then
      backup_v2rayn_config
      set_v2rayn_mode_forced_clear >/dev/null 2>&1 || true
    fi

    if ! remaining_summary="$(wait_for_proxy_to_clear)"; then
      :
    fi
  fi

  local final_message
  if [[ -n "$remaining_summary" ]]; then
    final_message=$'仍检测到系统代理：\n'"$remaining_summary"$'\n\n要继续清理吗？'
    local cleanup_reply
    cleanup_reply="$(show_dialog "$APP_TITLE" "$final_message" '继续清理||取消' '继续清理' 'caution' || true)"
    [[ "$cleanup_reply" == "继续清理" ]] || exit 0

    local admin_cleanup_result=""
    if ! admin_cleanup_result="$(run_admin_proxy_cleanup "$selected_client" 2>&1)"; then
      show_info "$APP_TITLE" $'清理失败。\n\n请手动检查代理设置。' 'stop'
      exit 1
    fi

    if ! remaining_summary="$(wait_for_proxy_to_clear)"; then
      :
    fi

    if [[ -n "$remaining_summary" ]]; then
      final_message=$'仍检测到系统代理：\n'"$remaining_summary"$'\n\n请手动检查后再关机。'
      show_info "$APP_TITLE" "$final_message" 'caution'
      exit 0
    fi
  fi

  final_message=$'代理已清理。\n\n现在关机吗？'

  local final_reply
  final_reply="$(show_dialog "$APP_TITLE" "$final_message" '关机||取消' '关机' 'note' || true)"
  if [[ "$final_reply" == "关机" ]]; then
    request_shutdown
  fi
}

run_shutdown_flow
