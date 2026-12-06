1. Patient Registration
2. register: function(e) {
    e.preventDefault();
    var em = $('re').trim().toLowerCase();

    if (DB.users.some(u => u.email == em))
        return say('Email already registered.');

    if ($('rp').length < 6)
        return say('Password must be at least 6 characters.');

    var u = {
        id: nid(),
        name: $('rn').trim(),
        email: em,
        phone: $('rph'),
        pw: $('rp'),
        role: 'patient',
        active: 1
    };

    DB.users.push(u);
    DB.pats.push({
        id: nid(),
        uid: u.id,
        dob: $('rd'),
        gender: $('rg'),
        address: $('ra')
    });

    save();
    say('Registration successful!');
}
User Login Authentication
login: function(e) {
    e.preventDefault();

    var u = DB.users.find(x =>
        x.email == $('le').trim().toLowerCase()
        && x.pw == $('lp')
    );

    if (!u) {
        S.msg = 'Invalid email or password.';
        return go();
    }

    if (!u.active) {
        S.msg = 'This account has been deactivated.';
        return go();
    }

    S.me = u;
    S.tab = TABS[u.role][0];
    go();
}
Available Appointment Slots
function slots(did, d, ignore) {
    if (!d || DB.unav.some(u =>
        u.did == did && u.date == d
    )) return [];

    var bk = DB.appts
        .filter(a => a.did == did &&
            a.date == d &&
            ACT.indexOf(a.status) >= 0 &&
            a.id != ignore)
        .map(a => a.time);

    var out = [];

    DB.sched.filter(s =>
        s.did == did && s.day == dayName(d)
    ).forEach(s => {
        for (var c = mins(s.s); c + 30 <= mins(s.e); c += 30) {
            var t = hm(c);
            if (bk.indexOf(t) < 0 &&
                new Date(d + 'T' + t) > new Date())
                out.push(t);
        }
    });

    return out.sort();
}
Booking an Appointment
slot: function(t) {
    var p = S.pk;
    var d = p.d;
    var doc = by('docs', p.did);

    if (slots(p.did, d, p.aid).indexOf(t) < 0) {
        S.msg = 'Sorry, that slot is no longer available.';
        return go();
    }

    var id = nid();

    DB.appts.push({
        id: id,
        pid: myPat().id,
        did: p.did,
        date: d,
        time: t,
        status: 'Booked',
        reason: 'General consultation'
    });

    save();
    S.msg = 'Appointment confirmed!';
    go();
}
Appointment Cancellation
cancel: function(id) {
    if (!confirm('Cancel appointment #' + id + '?'))
        return;

    var a = by('appts', id);
    a.status = 'Cancelled';

    var d = by('docs', a.did);

    nt(
        S.me.id,
        'Appointment Cancelled',
        'Appointment #' + id + ' has been cancelled.'
    );

    save();
    say('Appointment cancelled.');
}
