# RoomGrid PMS Quick Start

RoomGrid is a hosted PMS. This guide shows a property IT team how to call the
RoomGrid API, using a pilot property on booking.sandschina.com as the example.

The key in `config/roomgrid.env` is the public sandbox key printed in our docs
portal (`SYNTHETIC-8ccTZ1FrkeSwbCaedsWjm1vt`). It only works against
sandbox.roomgrid.example and is the same for everyone. Ask RoomGrid support for
your own key before going live.

    set -a; . config/roomgrid.env; set +a
    curl -H "Authorization: Bearer $ROOMGRID_API_KEY" "$ROOMGRID_URL/v1/properties"
