// ======================================================
// 2-Bit Arithmetic Logic Unit
// Performs: ADD, SUB, AND, OR, XOR
// ======================================================

module two_bit_alu (
    input  [1:0] A,        // First 2-bit input
    input  [1:0] B,        // Second 2-bit input
    input  [2:0] opcode,   // Operation selector
    output reg [1:0] Y,    // 2-bit result
    output reg Cout        // Carry/Borrow output
);

always @(*) 
begin
    // Default outputs
    Y = 2'b00;
    Cout = 1'b0;

    case (opcode)

        3'b000: begin
            {Cout, Y} = A + B;      // Addition
        end

        3'b001: begin
            {Cout, Y} = A - B;      // Subtraction
        end

        3'b010: begin
            Y = A & B;              // AND operation
        end

        3'b011: begin
            Y = A | B;              // OR operation
        end

        3'b100: begin
            Y = A ^ B;              // XOR operation
        end

        default: begin
            Y = 2'b00;
            Cout = 1'b0;
        end

    endcase
end

endmodule