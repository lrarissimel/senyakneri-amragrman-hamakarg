# Սենյակների ամրագրման համակարգ (React + Vite)

    npm install
    npm run dev      # բացեք http://localhost:5173
    npm run build    # արտադրական տարբերակ՝ dist/

Կառուցվածք՝
- src/data.js՝ սենյակները, աշխատանքային ժամերը
- src/utils.js՝ ժամերի ձևաչափում, համընկնման կանոն (overlaps), ստուգում (validate)
- src/storage.js՝ ամրագրումների պահում localStorage-ում
- src/components/՝ Timeline, TimeSelect, BookingForm
- src/pages/՝ RoomsPage, RoomPage, BookingsPage
- src/App.jsx՝ էջերի անցում (#rooms, #room-<id>, #bookings) և ընդհանուր state
