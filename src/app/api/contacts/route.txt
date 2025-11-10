// src/app/api/contacts/route.ts
import { NextResponse } from "next/server";
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

export async function GET() {
  const contacts = await prisma.contact.findMany({
    orderBy: { id: "desc" },
  });
  return NextResponse.json(contacts);
}

export async function POST(req: Request) {
  const data = await req.json();
  if (!data.name || !data.phone) {
    return NextResponse.json({ error: "Thiếu tên hoặc số điện thoại" }, { status: 400 });
  }
  const newContact = await prisma.contact.create({
    data: {
      name: data.name,
      phone: data.phone,
      email: data.email || null,
      note: data.note || null,
    },
  });
  return NextResponse.json(newContact);
}
