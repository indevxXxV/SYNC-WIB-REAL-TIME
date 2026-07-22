🕒 SYNC WIB REAL TIME (SA:MP / open.mp)

Script sederhana untuk menyinkronkan WorldTime server dengan WIB (UTC+7 / Jakarta). Offset akan otomatis disimpan ke file sehingga tetap sinkron meskipun server di-restart.

1. Tambahkan Script Berikut

new WIB_OFFSET = 7;

stock LoadWIBOffset()
{
    new File:f = fopen("wib_offset.cfg", io_read);
    if(!f)
    {
        SaveWIBOffset(7);
        printf("[WIBSync] Pertama kali jalan, default UTC+7 (WIB Jakarta).");
        return;
    }

    new buf[8];
    fread(f, buf, sizeof(buf));
    fclose(f);

    WIB_OFFSET = strval(buf);
    printf("[WIBSync] Offset loaded dari file: +%d jam", WIB_OFFSET);

    new _h, _m, _s;
    gettime(_h, _m, _s);

    WorldTime = (_h + WIB_OFFSET) % 24;
    SetWorldTime(WorldTime);
}

stock SaveWIBOffset(offset)
{
    new File:f = fopen("wib_offset.cfg", io_write);
    if(!f)
    {
        printf("[WIBSync] ERROR: Gagal tulis wib_offset.cfg!");
        return;
    }

    new buf[8];
    format(buf, sizeof(buf), "%d", offset);
    fwrite(f, buf);
    fclose(f);

    WIB_OFFSET = offset;

    new _h, _m, _s;
    gettime(_h, _m, _s);

    WorldTime = (_h + WIB_OFFSET) % 24;
    SetWorldTime(WorldTime);

    printf("[WIBSync] Offset disimpan: +%d jam, WorldTime = %d", offset, WorldTime);
}

---

2. Panggil pada "OnGameModeInit"

LoadWIBOffset();
SetWeather(WorldWeather);

---

3. Command "/setjam"

YCMD:setjam(playerid, params[], help)
{
    if(AccountData[playerid][pAdmin] < 5)
        return PermissionError(playerid);

    new jakarta_hour;
    if(sscanf(params, "d", jakarta_hour) || jakarta_hour < 0 || jakarta_hour > 23)
        return SUM(playerid, "/setjam [jam_jakarta_sekarang 0-23] | Contoh: jam 2 malam = /setjam 2");

    new server_h, server_m, server_s;
    gettime(server_h, server_m, server_s);

    new new_offset = (jakarta_hour - server_h + 24) % 24;

    SaveWIBOffset(new_offset);

    WorldTime = jakarta_hour;
    SetWorldTime(WorldTime);

    foreach(new ii : Player)
        SetPlayerTime(ii, WorldTime, 0);

    static string[144];
    format(string, sizeof(string),
        "(Server) "WHITE"Waktu server telah disinkronkan ke Jakarta! "YELLOW"Jam Server: %02d:xx "WHITE"-> "GREEN"Jam Jakarta: %02d:xx "WHITE"(Offset: +%d jam)",
        server_h, jakarta_hour, new_offset);

    foreach(new ii : Player)
        SendClientMessage(ii, Y_SERVER, string);

    SendStaffMessage(
        Y_LIGHTRED,
        "AdmCmd: %s Tangerang server time to Jakarta hour %d (offset: +%d).",
        AccountData[playerid][pAdminname],
        jakarta_hour,
        new_offset
    );

    return 1;
}

---

Cara Penggunaan

/setjam [0-23]

Contoh:

/setjam 2

Jika saat itu waktu di Jakarta menunjukkan pukul 02:00, maka sistem akan otomatis menghitung offset berdasarkan waktu server, menyimpannya ke "wib_offset.cfg", lalu menyinkronkan "WorldTime" untuk seluruh player.

---

Note

Semoga bermanfaat. Jika ada bug atau ingin mengembangkan fitur ini, silakan sesuaikan dengan kebutuhan gamemode kalian.